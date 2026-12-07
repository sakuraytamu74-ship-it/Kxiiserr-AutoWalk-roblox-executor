--[[
    AUTO WALK
    Made by kxiiserr
    MK-661
]]

local Players = game:GetService("Players")
local VirtualInputManager = game:GetService("VirtualInputManager")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "KxiiserrAutoWalk"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- MAIN FRAME
local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(260, 155)
frame.Position = UDim2.new(0.5, -130, 0.5, -77)
frame.BackgroundColor3 = Color3.fromRGB(17, 22, 32)
frame.BorderSizePixel = 0
frame.Active = true
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 14)
corner.Parent = frame

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(48, 62, 78)
stroke.Thickness = 1
stroke.Parent = frame

-- HEADER
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 48)
header.BackgroundColor3 = Color3.fromRGB(25, 33, 46)
header.BorderSizePixel = 0
header.Parent = frame

local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 14)
headerCorner.Parent = header

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -60, 0, 23)
title.Position = UDim2.fromOffset(15, 5)
title.BackgroundTransparency = 1
title.Text = "AUTO WALK"
title.TextColor3 = Color3.fromRGB(240, 245, 250)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = header

local creator = Instance.new("TextLabel")
creator.Size = UDim2.new(1, -60, 0, 15)
creator.Position = UDim2.fromOffset(15, 27)
creator.BackgroundTransparency = 1
creator.Text = "Made by kxiiserr"
creator.TextColor3 = Color3.fromRGB(120, 145, 165)
creator.Font = Enum.Font.Gotham
creator.TextSize = 10
creator.TextXAlignment = Enum.TextXAlignment.Left
creator.Parent = header

-- CLOSE BUTTON
local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.fromOffset(28, 28)
closeButton.Position = UDim2.new(1, -38, 0, 10)
closeButton.BackgroundColor3 = Color3.fromRGB(42, 51, 65)
closeButton.Text = "×"
closeButton.TextColor3 = Color3.fromRGB(220, 230, 240)
closeButton.Font = Enum.Font.GothamBold
closeButton.TextSize = 19
closeButton.AutoButtonColor = true
closeButton.Parent = header

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 8)
closeCorner.Parent = closeButton

-- STATUS
local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -30, 0, 22)
status.Position = UDim2.fromOffset(15, 57)
status.BackgroundTransparency = 1
status.Text = "●  WALKING ACTIVE"
status.TextColor3 = Color3.fromRGB(50, 210, 150)
status.Font = Enum.Font.GothamMedium
status.TextSize = 12
status.TextXAlignment = Enum.TextXAlignment.Left
status.Parent = frame

-- TOGGLE BUTTON
local button = Instance.new("TextButton")
button.Size = UDim2.new(1, -30, 0, 42)
button.Position = UDim2.fromOffset(15, 88)
button.BackgroundColor3 = Color3.fromRGB(20, 165, 120)
button.BorderSizePixel = 0
button.Text = "DISABLE AUTO WALK"
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.Font = Enum.Font.GothamBold
button.TextSize = 12
button.Parent = frame

local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 9)
buttonCorner.Parent = button

-- AUTO WALK
local active = true

local function setWalk(value)
    active = value

    status.Text = active and "●  WALKING ACTIVE" or "●  WALKING PAUSED"
    status.TextColor3 = active
        and Color3.fromRGB(50, 210, 150)
        or Color3.fromRGB(230, 110, 110)

    button.Text = active and "DISABLE AUTO WALK" or "ENABLE AUTO WALK"

    local color = active
        and Color3.fromRGB(20, 165, 120)
        or Color3.fromRGB(55, 75, 95)

    TweenService:Create(
        button,
        TweenInfo.new(0.2),
        {BackgroundColor3 = color}
    ):Play()

    VirtualInputManager:SendKeyEvent(
        active,
        Enum.KeyCode.W,
        false,
        game
    )
end

button.MouseButton1Click:Connect(function()
    setWalk(not active)
end)

-- DRAG SYSTEM
local dragging = false
local dragStart
local startPosition

header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        dragStart = input.Position
        startPosition = frame.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then

        local delta = input.Position - dragStart

        frame.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- CLOSE
closeButton.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- RELEASE W WHEN GUI IS DESTROYED
gui.Destroying:Connect(function()
    active = false

    VirtualInputManager:SendKeyEvent(
        false,
        Enum.KeyCode.W,
        false,
        game
    )
end)

-- START AUTOMATICALLY
setWalk(true)
