--[[
    outcome // aim
    Luau aimbot menu — executor-agnostic
    requires: any executor with Drawing (optional) + camera access
]]

local Players            = game:GetService("Players")
local RunService         = game:GetService("RunService")
local UserInputService   = game:GetService("UserInputService")
local Workspace          = game:GetService("Workspace")
local LocalPlayer        = Players.LocalPlayer

-- ================== CONFIG ==================
local Config = {
    Enabled     = false,
    FOV         = 150,
    Smoothing   = 0.18,        -- lerp factor per frame (0..1)
    TeamCheck   = true,
    WallCheck   = true,
    Humanize    = true,        -- random smoothing jitter, miss chance, micro-pauses
    ShowFOV     = true,
    TargetPart  = "Head",
    AimKey      = Enum.KeyCode.E,
}

local PARTS = { "Head", "HumanoidRootPart", "UpperTorso", "Torso" }
local partIdx = 1

-- ================== STATE ==================
local State = {
    Target           = nil,
    LastSwitch       = 0,
    MissUntil        = 0,
    IdleTime         = 0,
    Connections      = {},
    DrawingFOV       = nil,
    Gui              = nil,
}

-- ================== HELPERS ==================
local function camera()
    return Workspace.CurrentCamera
end

local function worldToViewport(worldPos)
    local cam = camera()
    if not cam then return nil end
    local screen, onScreen = cam:WorldToViewportPoint(worldPos)
    if onScreen and screen.Z > 0 then
        return Vector2.new(screen.X, screen.Y)
    end
    return nil
end

local function guiParent()
    local ok, p = pcall(function()
        if gethui then return gethui() end
        return game:GetService("CoreGui")
    end)
    if ok and p then return p end
    return LocalPlayer:WaitForChild("PlayerGui")
end

-- ================== FOV RING ==================
local function ensureFOV()
    if State.DrawingFOV or not Drawing then return end
    State.DrawingFOV = Drawing.new("Circle")
    State.DrawingFOV.Thickness   = 1
    State.DrawingFOV.NumSides    = 64
    State.DrawingFOV.Filled      = false
    State.DrawingFOV.Color       = Color3.fromRGB(180, 60, 255)
    State.DrawingFOV.Transparency = 0.65
end

local function updateFOV()
    ensureFOV()
    if not State.DrawingFOV then return end
    local cam = camera()
    if not cam then return end
    State.DrawingFOV.Visible  = Config.Enabled and Config.ShowFOV
    State.DrawingFOV.Position = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
    State.DrawingFOV.Radius   = Config.FOV
end

-- ================== TARGETING ==================
local function validTarget(player)
    if player == LocalPlayer then return false end
    local char = player.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    if Config.TeamCheck and player.Team and LocalPlayer.Team and player.Team == LocalPlayer.Team then
        return false
    end
    return true
end

local function targetPart(player)
    local char = player.Character
    if not char then return nil end
    local p = char:FindFirstChild(Config.TargetPart)
        or char:FindFirstChild("HumanoidRootPart")
        or char:FindFirstChild("UpperTorso")
        or char:FindFirstChild("Torso")
    return p
end

local function hasLOS(part)
    if not Config.WallCheck then return true end
    local cam = camera()
    if not cam then return false end
    local origin = cam.CFrame.Position
    local dir = part.Position - origin
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { LocalPlayer.Character, part.Parent }
    local hit = Workspace:Raycast(origin, dir, params)
    return hit == nil
end

local function findBest()
    local cam = camera()
    if not cam then return nil end
    local center = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
    local best, bestDist = nil, math.huge
    for _, player in ipairs(Players:GetPlayers()) do
        if validTarget(player) then
            local part = targetPart(player)
            if part then
                local screen = worldToViewport(part.Position)
                if screen then
                    local dist = (screen - center).Magnitude
                    if dist <= Config.FOV and dist < bestDist and hasLOS(part) then
                        bestDist = dist
                        best = { Player = player, Position = part.Position, Part = part }
                    end
                end
            end
        end
    end
    return best
end

-- ================== AIM ==================
local function humanSmooth(base)
    if not Config.Humanize then return base end
    local j = base * (0.85 + math.random() * 0.30)
    return math.clamp(j, 0.05, 0.90)
end

local function rollMiss()
    if not Config.Humanize then return false end
    local now = os.clock()
    if now < State.MissUntil then return true end
    if math.random() < 0.012 then
        State.MissUntil = now + 0.06 + math.random() * 0.10
        return true
    end
    return false
end

local function aim(target)
    if not target then return end
    local now = os.clock()
    local cam = camera()
    if not cam then return end

    -- target switch cooldown (prevents snap-on-snap flicking)
    if State.Target and State.Target.Player ~= target.Player then
        if now - State.LastSwitch < 0.25 + math.random() * 0.20 then
            return
        end
        State.LastSwitch = now
    end
    State.Target = target

    if rollMiss() then return end
    if Config.Humanize and math.random() < 0.02 then return end  -- micro-pause

    local aimPos = target.Position
    if Config.Humanize then
        aimPos = aimPos + Vector3.new(
            (math.random() - 0.5) * 0.08,
            (math.random() - 0.5) * 0.08,
            (math.random() - 0.5) * 0.08
        )
    end

    local camPos   = cam.CFrame.Position
    local dir      = (aimPos - camPos).Unit
    local desired  = CFrame.lookAt(camPos, camPos + dir)
    local alpha    = humanSmooth(Config.Smoothing)
    cam.CFrame = cam.CFrame:Lerp(desired, alpha)
end

-- ================== LOOP ==================
local function step(dt)
    if not Config.Enabled then
        State.Target = nil
        State.IdleTime = 0
        return
    end
    updateFOV()

    -- auto-disengage after 20s of nothing in FOV (behavioral: don't hold a locked state)
    local target = findBest()
    if not target then
        State.Target = nil
        State.IdleTime = State.IdleTime + dt
        if State.IdleTime > 20 then
            Config.Enabled = false
            State.IdleTime = 0
        end
        return
    end
    State.IdleTime = 0
    aim(target)
end

-- ================== GUI ==================
local function buildGui()
    local screen = Instance.new("ScreenGui")
    screen.Name = "outcome_aim_" .. tostring(math.random(1, 1e6))
    screen.ResetOnSpawn = false
    screen.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screen.Parent = guiParent()

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 260, 0, 360)
    frame.Position = UDim2.new(0, 60, 0, 60)
    frame.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    frame.BorderSizePixel = 0
    frame.Active = true
    frame.Draggable = true
    frame.Parent = screen
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 6)
    local stroke = Instance.new("UIStroke", frame)
    stroke.Color = Color3.fromRGB(180, 60, 255)
    stroke.Thickness = 1

    local title = Instance.new("TextLabel", frame)
    title.Size = UDim2.new(1, 0, 0, 34)
    title.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
    title.BorderSizePixel = 0
    title.Text = "  outcome // aim"
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.TextColor3 = Color3.fromRGB(220, 220, 230)
    title.Font = Enum.Font.GothamBold
    title.TextSize = 14
    Instance.new("UICorner", title).CornerRadius = UDim.new(0, 6)

    local container = Instance.new("Frame", frame)
    container.Size = UDim2.new(1, -20, 1, -50)
    container.Position = UDim2.new(0, 10, 0, 44)
    container.BackgroundTransparency = 1

    local list = Instance.new("UIListLayout", container)
    list.Padding = UDim.new(0, 6)
    list.SortOrder = Enum.SortOrder.LayoutOrder

    local function styleButton(btn)
        btn.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
        btn.BorderSizePixel = 0
        btn.TextColor3 = Color3.fromRGB(200, 200, 210)
        btn.Font = Enum.Font.Gotham
        btn.TextSize = 12
        btn.TextXAlignment = Enum.TextXAlignment.Left
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
    end

    local function toggle(labelFn, getter, setter, order)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 0, 0, 28)
        btn.LayoutOrder = order
        styleButton(btn)
        local function refresh()
            btn.Text = "  " .. labelFn() .. ": " .. (getter() and "on" or "off")
        end
        refresh()
        btn.MouseButton1Click:Connect(function()
            setter(not getter())
            refresh()
        end)
        btn.Parent = container
        return btn
    end

    local function cycle(labelFn, action, order)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 0, 0, 28)
        btn.LayoutOrder = order
        styleButton(btn)
        local function refresh() btn.Text = "  " .. labelFn() end
        refresh()
        btn.MouseButton1Click:Connect(function()
            action()
            refresh()
        end)
        btn.Parent = container
    end

    local function slider(labelFn, getter, setter, min, max, order, fmt)
        local wrap = Instance.new("Frame")
        wrap.Size = UDim2.new(1, 0, 0, 42)
        wrap.BackgroundTransparency = 1
        wrap.LayoutOrder = order
        wrap.Parent = container

        local lbl = Instance.new("TextLabel", wrap)
        lbl.Size = UDim2.new(1, 0, 0, 18)
        lbl.BackgroundTransparency = 1
        lbl.TextColor3 = Color3.fromRGB(200, 200, 210)
        lbl.Font = Enum.Font.Gotham
        lbl.TextSize = 12
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        local function refreshLabel()
            lbl.Text = labelFn() .. ": " .. string.format(fmt or "%.0f", getter())
        end
        refreshLabel()

        local bar = Instance.new("Frame", wrap)
        bar.Size = UDim2.new(1, 0, 0, 8)
        bar.Position = UDim2.new(0, 0, 0, 24)
        bar.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
        bar.BorderSizePixel = 0
        Instance.new("UICorner", bar).CornerRadius = UDim.new(0, 4)

        local fill = Instance.new("Frame", bar)
        fill.Size = UDim2.new((getter() - min) / (max - min), 0, 1, 0)
        fill.BackgroundColor3 = Color3.fromRGB(180, 60, 255)
        fill.BorderSizePixel = 0
        Instance.new("UICorner", fill).CornerRadius = UDim.new(0, 4)

        local dragging = false
        bar.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true end
        end)
        UserInputService.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
        end)
        UserInputService.InputChanged:Connect(function(input)
            if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
                local rel = math.clamp((input.Position.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
                setter(min + rel * (max - min))
                fill.Size = UDim2.new(rel, 0, 1, 0)
                refreshLabel()
            end
        end)
    end

    toggle(function() return "enabled [E]" end,
        function() return Config.Enabled end,
        function(v) Config.Enabled = v end, 1)

    toggle(function() return "team check" end,
        function() return Config.TeamCheck end,
        function(v) Config.TeamCheck = v end, 2)

    toggle(function() return "wall check" end,
        function() return Config.WallCheck end,
        function(v) Config.WallCheck = v end, 3)

    toggle(function() return "humanize" end,
        function() return Config.Humanize end,
        function(v) Config.Humanize = v end, 4)

    toggle(function() return "fov circle" end,
        function() return Config.ShowFOV end,
        function(v) Config.ShowFOV = v end, 5)

    cycle(function() return "target part: " .. Config.TargetPart end, function()
        partIdx = partIdx % #PARTS + 1
        Config.TargetPart = PARTS[partIdx]
    end, 6)

    slider(function() return "fov" end,
        function() return Config.FOV end,
        function(v) Config.FOV = v end, 30, 500, 7)

    slider(function() return "smoothing (x100)" end,
        function() return Config.Smoothing * 100 end,
        function(v) Config.Smoothing = v / 100 end, 5, 90, 8)

    State.Gui = screen
end

-- ================== KEYBIND ==================
local function bindKey()
    table.insert(State.Connections, UserInputService.InputBegan:Connect(function(input, gp)
        if gp then return end
        if input.KeyCode == Config.AimKey then
            Config.Enabled = not Config.Enabled
        end
    end))
end

-- ================== CLEANUP ==================
local function unload()
    for _, c in ipairs(State.Connections) do
        pcall(function() c:Disconnect() end)
    end
    State.Connections = {}
    if State.DrawingFOV then
        pcall(function() State.DrawingFOV:Remove() end)
        State.DrawingFOV = nil
    end
    if State.Gui then
        pcall(function() State.Gui:Destroy() end)
        State.Gui = nil
    end
    Config.Enabled = false
end

-- ================== INIT ==================
buildGui()
bindKey()
table.insert(State.Connections, RunService.RenderStepped:Connect(step))
table.insert(State.Connections, Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
    -- re-bind FOV ring on camera swap (respawn)
    if State.DrawingFOV then
        pcall(function() State.DrawingFOV:Remove() end)
        State.DrawingFOV = nil
    end
end))

-- expose unload handle on executor env
if getgenv then
    getgenv().outcome_aim = getgenv().outcome_aim or {}
    getgenv().outcome_aim.unload = unload
    getgenv().outcome_aim.config = Config
end
