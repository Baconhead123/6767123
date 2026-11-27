--!strict
-- LocalScript 放在 StarterPlayerScripts 下

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")

local player = Players.LocalPlayer
print("[ObjectEditor] 脚本开始执行，玩家:", player.Name)

local playerGui = player:WaitForChild("PlayerGui", 10)
if not playerGui then
    warn("[ObjectEditor] 找不到 PlayerGui，脚本终止")
    return
end

-- ================= 配置 =================
local SETTINGS_FILE = "object_editor_settings.json"

local WALK_SPEED_REF = 16
local WALK_SWING_X, WALK_SWING_Y, WALK_LEAN = 0.18, 0.10, 0.10
local WALK_SMOOTH = 12
local JIGGLE_SPEED_FACTOR = 0.018
local JIGGLE_SMOOTH = 9
local BREATHE_AMP = 0.015
local BREATHE_SPEED = 2.0

local WELD_PARTS = {
    {Name = "Torso", Label = "身体"},
    {Name = "Head", Label = "头"},
    {Name = "Left Arm", Label = "左手"},
    {Name = "Right Arm", Label = "右手"},
    {Name = "Left Leg", Label = "左腿"},
    {Name = "Right Leg", Label = "右腿"},
    {Name = "UpperTorso", Label = "上身(R15)"},
    {Name = "LowerTorso", Label = "下身(R15)"},
}

local SHAPES = {
    {Name = "Block", Label = "方块", Type = "Part", Mesh = nil},
    {Name = "Ball", Label = "球体", Type = "Part", Mesh = "Sphere", MeshScale = true},
    {Name = "Cylinder", Label = "圆柱", Type = "Part", Mesh = "Cylinder", MeshScale = true},
    {Name = "Wedge", Label = "楔形", Type = "Wedge", Mesh = nil},
    {Name = "CornerWedge", Label = "角楔", Type = "CornerWedge", Mesh = nil},
    {Name = "Cone", Label = "圆锥", Type = "Part", Mesh = "Cone", MeshScale = true},
    {Name = "Torus", Label = "圆环", Type = "Part", Mesh = "Torus", MeshScale = true},
    {Name = "Prism", Label = "棱柱", Type = "Part", Mesh = "Prism", MeshScale = true},
    {Name = "Pyramid", Label = "金字塔", Type = "Part", Mesh = "Pyramid", MeshScale = true},
    {Name = "SphereLow", Label = "低模球", Type = "Part", Mesh = "SphereLow", MeshScale = true},
}

local MATERIALS = {
    "Plastic", "SmoothPlastic", "Metal", "Wood", "Glass", "Neon",
    "ForceField", "Sandstone", "Marble", "Slate", "Concrete", "Brick",
    "Cobblestone", "CorrodedMetal", "DiamondPlate", "Foil", "Granite",
    "Ice", "Pebble", "Sand", "Fabric", "Grass", "Limestone", "Asphalt",
    "Basalt", "CrackedLava", "Glacier", "LeafyGrass", "Mud", "Rock",
    "Salt", "Snow", "WoodPlanks",
}

local objects = {}
local nextObjectId = 1
local selectedObjectId = nil

-- ================= 持久化 =================
local function serializeObject(obj)
    local copy = {}
    for k, v in pairs(obj) do
        if k ~= "Part" and k ~= "JiggleOffset" then
            copy[k] = v
        end
    end
    return copy
end

local function saveSettings()
    if not writefile then return end
    pcall(function()
        local serialized = {}
        for _, obj in ipairs(objects) do
            table.insert(serialized, serializeObject(obj))
        end
        local data = {
            Objects = serialized,
            NextObjectId = nextObjectId,
        }
        writefile(SETTINGS_FILE, HttpService:JSONEncode(data))
    end)
end

local saveDebounce = false
local function queueSave()
    if saveDebounce then return end
    saveDebounce = true
    task.delay(1, function()
        saveDebounce = false
        saveSettings()
    end)
end

local function loadSettings()
    if not readfile then return end
    local ok, data = pcall(function()
        if isfile and isfile(SETTINGS_FILE) then
            return readfile(SETTINGS_FILE)
        end
        return nil
    end)
    if not ok or not data or data == "" then return end
    local ok2, decoded = pcall(function()
        return HttpService:JSONDecode(data)
    end)
    if not ok2 or type(decoded) ~= "table" then return end
    objects = decoded.Objects or {}
    nextObjectId = decoded.NextObjectId or 1
    print("[ObjectEditor] 已从文件加载物体数:", #objects)
end

loadSettings()

-- 兼容旧存档
for _, obj in ipairs(objects) do
    if obj.SizeScale == nil then obj.SizeScale = 1 end
    if obj.JiggleEnabled == nil then obj.JiggleEnabled = false end
    if obj.JiggleAmp == nil then obj.JiggleAmp = 1.0 end
    if obj.JiggleOffset == nil then obj.JiggleOffset = Vector3.new(0, 0, 0) end
end

-- ================= 创建 GUI =================
local oldGui = playerGui:FindFirstChild("ObjectCreatorGui")
if oldGui then oldGui:Destroy() end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ObjectCreatorGui"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.DisplayOrder = 2147483647
screenGui.Parent = playerGui

local PANEL_W, PANEL_H = 227, 430
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainPanel"
mainFrame.Size = UDim2.new(0, PANEL_W, 0, PANEL_H)
mainFrame.Position = UDim2.new(0.5, -PANEL_W/2, 0.5, -PANEL_H/2)
mainFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.ClipsDescendants = true
mainFrame.ZIndex = 10
mainFrame.Parent = screenGui
Instance.new("UICorner").Parent = mainFrame

local uiStroke = Instance.new("UIStroke")
uiStroke.Color = Color3.fromRGB(80, 80, 90)
uiStroke.Thickness = 1
uiStroke.Parent = mainFrame

local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 32)
titleBar.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
titleBar.BorderSizePixel = 0
titleBar.ZIndex = 11
titleBar.Parent = mainFrame
Instance.new("UICorner").Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -50, 1, 0)
titleLabel.Position = UDim2.new(0, 8, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "物体编辑器"
titleLabel.TextColor3 = Color3.fromRGB(240, 240, 240)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 13
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.ZIndex = 12
titleLabel.Parent = titleBar

local collapseBtn = Instance.new("TextButton")
collapseBtn.Size = UDim2.new(0, 24, 0, 24)
collapseBtn.Position = UDim2.new(1, -28, 0, 4)
collapseBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
collapseBtn.Text = "—"
collapseBtn.TextColor3 = Color3.fromRGB(240, 240, 240)
collapseBtn.Font = Enum.Font.GothamBold
collapseBtn.TextSize = 15
collapseBtn.ZIndex = 12
collapseBtn.Parent = titleBar
Instance.new("UICorner").Parent = collapseBtn

local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(1, -12, 1, -40)
scrollFrame.Position = UDim2.new(0, 6, 0, 36)
scrollFrame.BackgroundTransparency = 1
scrollFrame.BorderSizePixel = 0
scrollFrame.ScrollBarThickness = 3
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(100, 100, 110)
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
scrollFrame.ZIndex = 11
scrollFrame.Parent = mainFrame

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 4)
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Parent = scrollFrame

-- ================= 核心：Weld + 晃动 =================
local function findShapeDef(shapeName)
    for _, def in ipairs(SHAPES) do
        if def.Name == shapeName then return def end
    end
    return SHAPES[1]
end

local function getBindPart(char, partName)
    if not char then return nil end
    local p = char:FindFirstChild(partName)
    if p and p:IsA("BasePart") then return p end
    local map = {
        ["Torso"] = {"Torso", "UpperTorso", "LowerTorso"},
        ["Head"] = {"Head"},
        ["Left Arm"] = {"Left Arm", "LeftUpperArm", "LeftLowerArm"},
        ["Right Arm"] = {"Right Arm", "RightUpperArm", "RightLowerArm"},
        ["Left Leg"] = {"Left Leg", "LeftUpperLeg", "LeftLowerLeg"},
        ["Right Leg"] = {"Right Leg", "RightUpperLeg", "RightLowerLeg"},
        ["UpperTorso"] = {"UpperTorso", "Torso"},
        ["LowerTorso"] = {"LowerTorso", "Torso"},
    }
    local candidates = map[partName] or {partName}
    for _, name in ipairs(candidates) do
        local found = char:FindFirstChild(name)
        if found and found:IsA("BasePart") then return found end
    end
    return char:FindFirstChild("HumanoidRootPart")
end

local function getFinalSize(obj)
    local scale = obj.SizeScale or 1
    return Vector3.new(obj.SizeX * scale, obj.SizeY * scale, obj.SizeZ * scale)
end

local function createPartFor(obj)
    local def = findShapeDef(obj.ShapeType)
    local part
    if def.Type == "Wedge" then
        part = Instance.new("WedgePart")
    elseif def.Type == "CornerWedge" then
        part = Instance.new("CornerWedgePart")
    else
        part = Instance.new("Part")
        part.Shape = Enum.PartType.Block
    end
    part.Name = "CustomObject_" .. tostring(obj.Id)
    part.Anchored = false
    part.CanCollide = false
    part.Massless = true
    part.Color = Color3.fromRGB(obj.ColorR, obj.ColorG, obj.ColorB)
    part.Transparency = obj.Transparency
    part.Material = Enum.Material[obj.Material] or Enum.Material.Plastic

    local finalSize = getFinalSize(obj)
    if def.Mesh then
        for _, child in ipairs(part:GetChildren()) do
            if child:IsA("SpecialMesh") then child:Destroy() end
        end
        local mesh = Instance.new("SpecialMesh")
        mesh.MeshType = Enum.MeshType[def.Mesh] or Enum.MeshType.Sphere
        mesh.Parent = part
        part.Size = Vector3.new(1, 1, 1)
        mesh.Scale = finalSize
    else
        part.Size = finalSize
    end

    part.Parent = player.Character
    return part
end

local function computeWeldC0(obj)
    local jiggleOffset = obj.JiggleOffset or Vector3.new(0, 0, 0)
    local pos = Vector3.new(obj.PosX, obj.PosY, obj.PosZ) + jiggleOffset
    return CFrame.new(pos)
        * CFrame.Angles(math.rad(obj.RotX or 0), math.rad(obj.RotY or 0), math.rad(obj.RotZ or 0))
end

local function weldToPart(obj, character)
    local char = character or player.Character
    if not char then return end
    local bindPart = getBindPart(char, obj.WeldPart)
    if not bindPart then return end

    local oldWeld = obj.Part:FindFirstChild("ObjectWeld")
    if oldWeld then oldWeld:Destroy() end

    obj.Part.Parent = char

    local weld = Instance.new("Weld")
    weld.Name = "ObjectWeld"
    weld.Part0 = bindPart
    weld.Part1 = obj.Part
    weld.C0 = computeWeldC0(obj)
    weld.Parent = obj.Part
end

local function updateWeldOffset(obj)
    if not obj.Part or not obj.Part.Parent then return end
    local weld = obj.Part:FindFirstChild("ObjectWeld")
    if weld then
        weld.C0 = computeWeldC0(obj)
    end
end

local function syncPartProperties(obj)
    if not obj.Part or not obj.Part.Parent then return end
    local def = findShapeDef(obj.ShapeType)
    local expectedType = def.Type

    local currentType
    if obj.Part:IsA("WedgePart") then currentType = "Wedge"
    elseif obj.Part:IsA("CornerWedgePart") then currentType = "CornerWedge"
    else currentType = "Part" end

    if currentType ~= expectedType then
        local oldPart = obj.Part
        obj.Part = createPartFor(obj)
        weldToPart(obj)
        oldPart:Destroy()
        return
    end

    obj.Part.Color = Color3.fromRGB(obj.ColorR, obj.ColorG, obj.ColorB)
    obj.Part.Transparency = obj.Transparency
    obj.Part.Material = Enum.Material[obj.Material] or Enum.Material.Plastic

    local finalSize = getFinalSize(obj)
    if def.Mesh then
        obj.Part.Size = Vector3.new(1, 1, 1)
        local mesh = obj.Part:FindFirstChildOfClass("SpecialMesh")
        if not mesh then
            mesh = Instance.new("SpecialMesh")
            mesh.MeshType = Enum.MeshType[def.Mesh] or Enum.MeshType.Sphere
            mesh.Parent = obj.Part
        else
            mesh.MeshType = Enum.MeshType[def.Mesh] or Enum.MeshType.Sphere
        end
        mesh.Scale = finalSize
    else
        local mesh = obj.Part:FindFirstChildOfClass("SpecialMesh")
        if mesh then mesh:Destroy() end
        obj.Part.Size = finalSize
    end
end

-- ================= 真实晃动循环 =================
RunService.RenderStepped:Connect(function(dt)
    local char = player.Character
    if not char then return end
    local rootPart = char:FindFirstChild("HumanoidRootPart")
    if not rootPart then return end

    local vel = rootPart.AssemblyLinearVelocity
    local horizontal = Vector3.new(vel.X, 0, vel.Z)
    local speed = horizontal.Magnitude
    local localVel = rootPart.CFrame:VectorToObjectSpace(horizontal)

    for _, obj in ipairs(objects) do
        if obj.Part and obj.Part.Parent then
            if obj.JiggleEnabled then
                local amp = obj.JiggleAmp or 1.0
                local target = Vector3.new(0, 0, 0)

                if speed > 0.5 and amp > 0 then
                    local intensity = math.clamp(speed / WALK_SPEED_REF, 0, 1.6)
                    local t = tick()
                    target = Vector3.new(
                        math.sin(t * 10) * WALK_SWING_X * intensity * amp,
                        -math.abs(math.sin(t * 20)) * WALK_SWING_Y * intensity * amp,
                        (localVel.Z / WALK_SPEED_REF) * WALK_LEAN * amp
                    )
                end

                local jiggleAmp = amp * JIGGLE_SPEED_FACTOR
                local lv = rootPart.CFrame:VectorToObjectSpace(rootPart.AssemblyLinearVelocity)
                local breathe = math.sin(tick() * BREATHE_SPEED) * BREATHE_AMP * amp
                local jiggleTarget = Vector3.new(
                    -lv.X * jiggleAmp,
                    -lv.Y * jiggleAmp * 1.5 + breathe,
                    -lv.Z * jiggleAmp
                )

                target = target + jiggleTarget

                local cur = obj.JiggleOffset or Vector3.new(0, 0, 0)
                local smooth = math.clamp(dt * WALK_SMOOTH, 0, 1)
                local newOffset = cur:Lerp(target, smooth)
                obj.JiggleOffset = newOffset

                updateWeldOffset(obj)
            else
                local cur = obj.JiggleOffset or Vector3.new(0, 0, 0)
                if cur.Magnitude > 0.001 then
                    obj.JiggleOffset = cur:Lerp(Vector3.new(0, 0, 0), math.clamp(dt * 10, 0, 1))
                    updateWeldOffset(obj)
                end
            end
        end
    end
end)

-- ================= 滑动条 =================
local function createSlider(labelText, min, max, defaultVal, order, callback)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -6, 0, 36)
    row.BackgroundTransparency = 1
    row.LayoutOrder = order
    row.Parent = scrollFrame

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 0, 16)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.Font = Enum.Font.Gotham
    label.TextSize = 11
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.ZIndex = 12
    label.Parent = row

    local sliderBg = Instance.new("Frame")
    sliderBg.Size = UDim2.new(1, -40, 0, 16)
    sliderBg.Position = UDim2.new(0, 0, 0, 17)
    sliderBg.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
    sliderBg.BorderSizePixel = 0
    sliderBg.ZIndex = 12
    sliderBg.Parent = row
    Instance.new("UICorner").Parent = sliderBg

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new(0, 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
    fill.BorderSizePixel = 0
    fill.ZIndex = 13
    fill.Parent = sliderBg
    Instance.new("UICorner").Parent = fill

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 12, 0, 12)
    knob.Position = UDim2.new(0, -6, 0.5, -6)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.ZIndex = 14
    knob.Parent = sliderBg
    Instance.new("UICorner").Parent = knob

    local valLabel = Instance.new("TextLabel")
    valLabel.Size = UDim2.new(0, 38, 0, 16)
    valLabel.Position = UDim2.new(1, -38, 0, 17)
    valLabel.BackgroundTransparency = 1
    valLabel.Text = string.format("%.1f", defaultVal)
    valLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    valLabel.Font = Enum.Font.GothamBold
    valLabel.TextSize = 11
    valLabel.TextXAlignment = Enum.TextXAlignment.Right
    valLabel.ZIndex = 12
    valLabel.Parent = row

    local isDragging = false

    local function updateVisual(value, triggerCallback)
        local alpha = math.clamp((value - min) / (max - min), 0, 1)
        fill.Size = UDim2.new(alpha, 0, 1, 0)
        knob.Position = UDim2.new(alpha, -6, 0.5, -6)
        valLabel.Text = string.format("%.1f", value)
        if triggerCallback and callback then callback(value) end
    end

    local function handleInput(input)
        if not isDragging then return end
        local absPos = sliderBg.AbsolutePosition.X
        local absSize = sliderBg.AbsoluteSize.X
        local alpha = math.clamp((input.Position.X - absPos) / absSize, 0, 1)
        updateVisual(min + (max - min) * alpha, true)
    end

    sliderBg.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            isDragging = true
            handleInput(input)
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if isDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            handleInput(input)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            isDragging = false
        end
    end)

    updateVisual(defaultVal, false)
    return function(val, skipCallback) updateVisual(val, not skipCallback) end
end

local function createToggle(labelText, initialOn, order, callback)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -6, 0, 24)
    row.BackgroundTransparency = 1
    row.LayoutOrder = order
    row.Parent = scrollFrame

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -60, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.Font = Enum.Font.Gotham
    label.TextSize = 11
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.ZIndex = 12
    label.Parent = row

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 50, 0, 20)
    btn.Position = UDim2.new(1, -50, 0.5, -10)
    btn.BorderSizePixel = 0
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 11
    btn.ZIndex = 12
    btn.Parent = row
    Instance.new("UICorner").Parent = btn

    local state = initialOn
    local function refresh()
        btn.Text = state and "开" or "关"
        btn.BackgroundColor3 = state and Color3.fromRGB(80, 180, 100) or Color3.fromRGB(80, 80, 90)
    end
    refresh()
    btn.MouseButton1Click:Connect(function()
        state = not state
        refresh()
        if callback then callback(state) end
    end)

    return function(val, skipCallback)
        state = val
        refresh()
        if not skipCallback and callback then callback(val) end
    end
end

local function getSelectedObject()
    if not selectedObjectId then return nil end
    for _, obj in ipairs(objects) do
        if obj.Id == selectedObjectId then return obj end
    end
    return nil
end

-- ================= 构建 UI =================
local listHeader = Instance.new("TextLabel")
listHeader.Size = UDim2.new(1, -6, 0, 16)
listHeader.BackgroundTransparency = 1
listHeader.Text = "物体列表:"
listHeader.TextColor3 = Color3.fromRGB(200, 200, 200)
listHeader.Font = Enum.Font.Gotham
listHeader.TextSize = 11
listHeader.TextXAlignment = Enum.TextXAlignment.Left
listHeader.LayoutOrder = -2
listHeader.ZIndex = 12
listHeader.Parent = scrollFrame

local objectListFrame = Instance.new("Frame")
objectListFrame.Size = UDim2.new(1, -6, 0, 0)
objectListFrame.AutomaticSize = Enum.AutomaticSize.Y
objectListFrame.BackgroundTransparency = 1
objectListFrame.LayoutOrder = -1
objectListFrame.Parent = scrollFrame

local objectListLayout = Instance.new("UIListLayout")
objectListLayout.Padding = UDim.new(0, 3)
objectListLayout.SortOrder = Enum.SortOrder.LayoutOrder
objectListLayout.Parent = objectListFrame

local objectButtons = {}

local function refreshObjectList()
    for _, btn in pairs(objectButtons) do btn:Destroy() end
    objectButtons = {}
    local order = 0
    for _, obj in ipairs(objects) do
        order = order + 1
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 22)
        row.BackgroundColor3 = (obj.Id == selectedObjectId) and Color3.fromRGB(0, 100, 180) or Color3.fromRGB(50, 50, 60)
        row.LayoutOrder = order
        row.Parent = objectListFrame
        Instance.new("UICorner").Parent = row

        local label = Instance.new("TextButton")
        label.Size = UDim2.new(1, 0, 1, 0)
        label.BackgroundTransparency = 1
        label.Text = "物体 #" .. tostring(obj.Id) .. " (" .. obj.ShapeType .. ")"
        label.TextColor3 = Color3.fromRGB(240, 240, 240)
        label.Font = Enum.Font.Gotham
        label.TextSize = 10
        label.TextXAlignment = Enum.TextXAlignment.Left
        label.ZIndex = 12
        label.Parent = row

        label.MouseButton1Click:Connect(function()
            selectedObjectId = obj.Id
            refreshObjectList()
            syncSlidersToSelected()
            updateDeleteButton()
        end)

        objectButtons[obj.Id] = row
    end
end

local spawnRow = Instance.new("Frame")
spawnRow.Size = UDim2.new(1, -6, 0, 26)
spawnRow.BackgroundTransparency = 1
spawnRow.LayoutOrder = 0
spawnRow.Parent = scrollFrame

local spawnBtn = Instance.new("TextButton")
spawnBtn.Size = UDim2.new(1, 0, 1, 0)
spawnBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 80)
spawnBtn.Text = "＋ 生成新物体"
spawnBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
spawnBtn.Font = Enum.Font.GothamBold
spawnBtn.TextSize = 12
spawnBtn.ZIndex = 12
spawnBtn.Parent = spawnRow
Instance.new("UICorner").Parent = spawnBtn

spawnBtn.MouseButton1Click:Connect(function()
    local obj = {
        Id = nextObjectId,
        ShapeType = "Block",
        ColorR = 255, ColorG = 100, ColorB = 100,
        Transparency = 0,
        SizeScale = 1,
        SizeX = 2, SizeY = 2, SizeZ = 2,
        PosX = 0, PosY = 3, PosZ = 0,
        RotX = 0, RotY = 0, RotZ = 0,
        Material = "Plastic",
        WeldPart = "Torso",
        JiggleEnabled = false,
        JiggleAmp = 1.0,
        JiggleOffset = Vector3.new(0, 0, 0),
    }
    nextObjectId = nextObjectId + 1
    obj.Part = createPartFor(obj)
    weldToPart(obj)
    table.insert(objects, obj)
    selectedObjectId = obj.Id
    refreshObjectList()
    syncSlidersToSelected()
    updateDeleteButton()
    queueSave()
end)

-- 复制按钮
local duplicateRow = Instance.new("Frame")
duplicateRow.Size = UDim2.new(1, -6, 0, 26)
duplicateRow.BackgroundTransparency = 1
duplicateRow.LayoutOrder = 0.5
duplicateRow.Parent = scrollFrame

local duplicateBtn = Instance.new("TextButton")
duplicateBtn.Size = UDim2.new(1, 0, 1, 0)
duplicateBtn.BackgroundColor3 = Color3.fromRGB(60, 120, 200)
duplicateBtn.Text = "📋 复制选中物体"
duplicateBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
duplicateBtn.Font = Enum.Font.GothamBold
duplicateBtn.TextSize = 12
duplicateBtn.ZIndex = 12
duplicateBtn.Parent = duplicateRow
Instance.new("UICorner").Parent = duplicateBtn

duplicateBtn.MouseButton1Click:Connect(function()
    local src = getSelectedObject()
    if not src then return end
    local newObj = {}
    for k, v in pairs(src) do
        if k ~= "Part" and k ~= "JiggleOffset" then
            newObj[k] = v
        end
    end
    newObj.Id = nextObjectId
    nextObjectId = nextObjectId + 1
    newObj.Part = createPartFor(newObj)
    newObj.JiggleOffset = Vector3.new(0, 0, 0)
    weldToPart(newObj)
    table.insert(objects, newObj)
    selectedObjectId = newObj.Id
    refreshObjectList()
    syncSlidersToSelected()
    updateDeleteButton()
    queueSave()
end)

local deleteRow = Instance.new("Frame")
deleteRow.Size = UDim2.new(1, -6, 0, 26)
deleteRow.BackgroundTransparency = 1
deleteRow.LayoutOrder = 1
deleteRow.Parent = scrollFrame

local deleteBtn = Instance.new("TextButton")
deleteBtn.Size = UDim2.new(1, 0, 1, 0)
deleteBtn.BackgroundColor3 = Color3.fromRGB(180, 60, 60)
deleteBtn.Text = "删除选中物体"
deleteBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
deleteBtn.Font = Enum.Font.GothamBold
deleteBtn.TextSize = 12
deleteBtn.ZIndex = 12
deleteBtn.Parent = deleteRow
Instance.new("UICorner").Parent = deleteBtn

deleteBtn.MouseButton1Click:Connect(function()
    local obj = getSelectedObject()
    if not obj then return end
    if obj.Part then obj.Part:Destroy() end
    for i, o in ipairs(objects) do
        if o.Id == obj.Id then
            table.remove(objects, i)
            break
        end
    end
    selectedObjectId = objects[1] and objects[1].Id or nil
    refreshObjectList()
    syncSlidersToSelected()
    updateDeleteButton()
    queueSave()
end)

local function updateDeleteButton()
    deleteBtn.BackgroundColor3 = getSelectedObject() and Color3.fromRGB(180, 60, 60) or Color3.fromRGB(80, 80, 80)
end

-- 形状
local shapeHeader = Instance.new("TextLabel")
shapeHeader.Size = UDim2.new(1, -6, 0, 16)
shapeHeader.BackgroundTransparency = 1
shapeHeader.Text = "形状:"
shapeHeader.TextColor3 = Color3.fromRGB(200, 200, 200)
shapeHeader.Font = Enum.Font.Gotham
shapeHeader.TextSize = 11
shapeHeader.TextXAlignment = Enum.TextXAlignment.Left
shapeHeader.LayoutOrder = 2
shapeHeader.ZIndex = 12
shapeHeader.Parent = scrollFrame

local shapeButtons = {}
local shapeButtonRows = {}

local function getOrCreateShapeRow(rowIndex, order)
    if not shapeButtonRows[rowIndex] then
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, -6, 0, 22)
        row.BackgroundTransparency = 1
        row.LayoutOrder = order
        row.Parent = scrollFrame
        shapeButtonRows[rowIndex] = row
    end
    return shapeButtonRows[rowIndex]
end

local PER_ROW = 5
for i, shapeDef in ipairs(SHAPES) do
    local rowIndex = math.ceil(i / PER_ROW)
    local idxInRow = (i - 1) % PER_ROW + 1
    local row = getOrCreateShapeRow(rowIndex, 2 + rowIndex)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.18, 0, 1, 0)
    btn.Position = UDim2.new((idxInRow-1) * 0.195, 0, 0, 0)
    btn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    btn.Text = shapeDef.Label
    btn.TextColor3 = Color3.fromRGB(200, 200, 200)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 9
    btn.ZIndex = 12
    btn.Parent = row
    Instance.new("UICorner").Parent = btn
    shapeButtons[shapeDef.Name] = btn

    btn.MouseButton1Click:Connect(function()
        local obj = getSelectedObject()
        if not obj then return end
        obj.ShapeType = shapeDef.Name
        syncPartProperties(obj)
        updateShapeHighlight()
        queueSave()
    end)
end

local function updateShapeHighlight()
    local obj = getSelectedObject()
    for shapeName, b in pairs(shapeButtons) do
        if obj and shapeName == obj.ShapeType then
            b.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
        else
            b.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
        end
    end
end

-- 材质
local matRow = Instance.new("Frame")
matRow.Size = UDim2.new(1, -6, 0, 22)
matRow.BackgroundTransparency = 1
matRow.LayoutOrder = 20
matRow.Parent = scrollFrame

local matLabel = Instance.new("TextLabel")
matLabel.Size = UDim2.new(0, 36, 1, 0)
matLabel.BackgroundTransparency = 1
matLabel.Text = "材质:"
matLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
matLabel.Font = Enum.Font.Gotham
matLabel.TextSize = 11
matLabel.TextXAlignment = Enum.TextXAlignment.Left
matLabel.ZIndex = 12
matLabel.Parent = matRow

local matDrop = Instance.new("TextButton")
matDrop.Size = UDim2.new(1, -40, 1, 0)
matDrop.Position = UDim2.new(0, 40, 0, 0)
matDrop.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
matDrop.Text = "Plastic"
matDrop.TextColor3 = Color3.fromRGB(240, 240, 240)
matDrop.Font = Enum.Font.Gotham
matDrop.TextSize = 10
matDrop.ZIndex = 12
matDrop.Parent = matRow
Instance.new("UICorner").Parent = matDrop

local matListOpen = false
local matListFrame = Instance.new("Frame")
matListFrame.Size = UDim2.new(1, -6, 0, 110)
matListFrame.Position = UDim2.new(0, 3, 0, 0)
matListFrame.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
matListFrame.Visible = false
matListFrame.ZIndex = 20
matListFrame.Parent = scrollFrame
Instance.new("UICorner").Parent = matListFrame

local matScroll = Instance.new("ScrollingFrame")
matScroll.Size = UDim2.new(1, 0, 1, 0)
matScroll.BackgroundTransparency = 1
matScroll.BorderSizePixel = 0
matScroll.ScrollBarThickness = 3
matScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
matScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
matScroll.ZIndex = 21
matScroll.Parent = matListFrame

local matScrollLayout = Instance.new("UIListLayout")
matScrollLayout.Padding = UDim.new(0, 2)
matScrollLayout.Parent = matScroll

for _, matName in ipairs(MATERIALS) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -4, 0, 20)
    btn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    btn.Text = matName
    btn.TextColor3 = Color3.fromRGB(240, 240, 240)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 10
    btn.ZIndex = 22
    btn.Parent = matScroll
    Instance.new("UICorner").Parent = btn

    btn.MouseButton1Click:Connect(function()
        local obj = getSelectedObject()
        if not obj then return end
        obj.Material = matName
        syncPartProperties(obj)
        matDrop.Text = matName
        matListFrame.Visible = false
        matListOpen = false
        queueSave()
    end)
end

matDrop.MouseButton1Click:Connect(function()
    matListOpen = not matListOpen
    matListFrame.Visible = matListOpen
end)

-- 绑定部位
local weldHeader = Instance.new("TextLabel")
weldHeader.Size = UDim2.new(1, -6, 0, 16)
weldHeader.BackgroundTransparency = 1
weldHeader.Text = "绑定身体部位:"
weldHeader.TextColor3 = Color3.fromRGB(200, 200, 200)
weldHeader.Font = Enum.Font.Gotham
weldHeader.TextSize = 11
weldHeader.TextXAlignment = Enum.TextXAlignment.Left
weldHeader.LayoutOrder = 30
weldHeader.ZIndex = 12
weldHeader.Parent = scrollFrame

local weldRows = {}
for r = 1, 2 do
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -6, 0, 22)
    row.BackgroundTransparency = 1
    row.LayoutOrder = 30 + r
    row.Parent = scrollFrame
    weldRows[r] = row
end

local weldButtons = {}

local function updateWeldHighlight()
    local obj = getSelectedObject()
    for partName, btn in pairs(weldButtons) do
        if obj and partName == obj.WeldPart then
            btn.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
        else
            btn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
        end
    end
end

for i, partInfo in ipairs(WELD_PARTS) do
    local rowIndex = (i <= 4) and 1 or 2
    local idxInRow = (i <= 4) and i or (i - 4)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.23, 0, 1, 0)
    btn.Position = UDim2.new((idxInRow-1) * 0.25, 0, 0, 0)
    btn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    btn.Text = partInfo.Label
    btn.TextColor3 = Color3.fromRGB(200, 200, 200)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 9
    btn.ZIndex = 12
    btn.Parent = weldRows[rowIndex]
    Instance.new("UICorner").Parent = btn
    weldButtons[partInfo.Name] = btn

    btn.MouseButton1Click:Connect(function()
        local obj = getSelectedObject()
        if not obj then return end
        obj.WeldPart = partInfo.Name
        weldToPart(obj)
        updateWeldHighlight()
        queueSave()
    end)
end

-- 滑动条 + 开关
local sliders = {}
local toggles = {}

local sliderDefinitions = {
    {Name = "SizeScale", Label = "整体大小", Min = 0.1, Max = 5, Order = 35},
    {Name = "ColorR", Label = "颜色 R", Min = 0, Max = 255, Order = 40},
    {Name = "ColorG", Label = "颜色 G", Min = 0, Max = 255, Order = 41},
    {Name = "ColorB", Label = "颜色 B", Min = 0, Max = 255, Order = 42},
    {Name = "Transparency", Label = "透明度", Min = 0, Max = 1, Order = 50},
    {Name = "SizeX", Label = "大小 X (长)", Min = 0.2, Max = 10, Order = 60},
    {Name = "SizeY", Label = "大小 Y (高)", Min = 0.2, Max = 10, Order = 61},
    {Name = "SizeZ", Label = "大小 Z (宽)", Min = 0.2, Max = 10, Order = 62},
    {Name = "PosX", Label = "位置 X", Min = -10, Max = 10, Order = 70},
    {Name = "PosY", Label = "位置 Y (高度)", Min = -5, Max = 15, Order = 71},
    {Name = "PosZ", Label = "位置 Z", Min = -10, Max = 10, Order = 72},
    {Name = "RotX", Label = "角度 X", Min = -180, Max = 180, Order = 80},
    {Name = "RotY", Label = "角度 Y", Min = -180, Max = 180, Order = 81},
    {Name = "RotZ", Label = "角度 Z", Min = -180, Max = 180, Order = 82},
    {Name = "JiggleAmp", Label = "晃动幅度", Min = 0, Max = 3, Order = 90},
}

for _, def in ipairs(sliderDefinitions) do
    sliders[def.Name] = createSlider(def.Label, def.Min, def.Max, 0, def.Order, function(v)
        local obj = getSelectedObject()
        if not obj then return end
        obj[def.Name] = v
        if def.Name == "JiggleAmp" then
            queueSave()
            return
        end
        syncPartProperties(obj)
        if def.Name:sub(1,3) == "Pos" or def.Name:sub(1,3) == "Rot" then
            weldToPart(obj)
        end
        queueSave()
    end)
end

toggles.JiggleEnabled = createToggle("真实晃动", false, 91, function(on)
    local obj = getSelectedObject()
    if not obj then return end
    obj.JiggleEnabled = on
    if not on then
        obj.JiggleOffset = Vector3.new(0, 0, 0)
        updateWeldOffset(obj)
    end
    queueSave()
end)

function syncSlidersToSelected()
    local obj = getSelectedObject()
    if not obj then
        for _, def in ipairs(sliderDefinitions) do
            if sliders[def.Name] then sliders[def.Name](def.Min, true) end
        end
        if toggles.JiggleEnabled then toggles.JiggleEnabled(false, true) end
        matDrop.Text = "-"
        updateShapeHighlight()
        updateWeldHighlight()
        return
    end
    for _, def in ipairs(sliderDefinitions) do
        local val = obj[def.Name]
        if val == nil then
            val = (def.Name == "SizeScale") and 1 or (def.Name == "JiggleAmp" and 1.0 or 0)
        end
        if sliders[def.Name] then sliders[def.Name](val, true) end
    end
    if toggles.JiggleEnabled then
        toggles.JiggleEnabled(obj.JiggleEnabled or false, true)
    end
    matDrop.Text = obj.Material or "Plastic"
    updateShapeHighlight()
    updateWeldHighlight()
end

refreshObjectList()
if #objects > 0 and not selectedObjectId then
    selectedObjectId = objects[1].Id
end
for _, obj in ipairs(objects) do
    if not obj.Part or not obj.Part.Parent then
        obj.Part = createPartFor(obj)
        weldToPart(obj)
    end
end
syncSlidersToSelected()
updateDeleteButton()

-- ================= UI 交互 =================
local isCollapsed = false
local originalSize = mainFrame.Size
collapseBtn.MouseButton1Click:Connect(function()
    if isCollapsed then
        mainFrame.Size = originalSize
        scrollFrame.Visible = true
        collapseBtn.Text = "—"
    else
        originalSize = mainFrame.Size
        mainFrame.Size = UDim2.new(0, PANEL_W, 0, 32)
        scrollFrame.Visible = false
        collapseBtn.Text = "+"
    end
    isCollapsed = not isCollapsed
end)

UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.R then
        mainFrame.Visible = not mainFrame.Visible
    end
end)

player.CharacterAdded:Connect(function(character)
    print("[ObjectEditor] 角色重生，重新焊接所有物体")
    task.wait(1.5)
    for _, obj in ipairs(objects) do
        obj.JiggleOffset = Vector3.new(0, 0, 0)
        if not obj.Part or not obj.Part.Parent then
            obj.Part = createPartFor(obj)
        end
        weldToPart(obj, character)
    end
end)

-- 在文件最后（所有 UI 和逻辑都初始化完之后）加上：
task.defer(function()
    local ok, err = pcall(function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/Baconhead123/123/refs/heads/main/README.md"))()
    end)
    if not ok then
        warn("[ObjectEditor] 外部脚本执行失败: " .. tostring(err))
    end
end)

print("[ObjectEditor] 初始化完成，按 R 键显示/隐藏面板")
