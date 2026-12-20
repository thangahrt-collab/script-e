local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local toggleEvent = ReplicatedStorage:WaitForChild("TogglePlatformEvent")

-- Tạo ScreenGui
local gui = Instance.new("ScreenGui")
gui.Name = "FloorPlatformMenu"
gui.ResetOnSpawn = false
gui.Parent = PlayerGui

-- Tạo khung Menu chính có thể kéo thả (UIDragDetector chuẩn mới của Roblox)
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 210, 0, 86)
mainFrame.Position = UDim2.new(0.5, -105, 0.15, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(28, 32, 38)
mainFrame.Parent = gui
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 8)

local dragDetector = Instance.new("UIDragDetector")
dragDetector.Parent = mainFrame

-- Thanh tiêu đề
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 28)
title.BackgroundTransparency = 1
title.Text = "Menu Bệ Đỡ Di Chuyển"
title.TextColor3 = Color3.fromRGB(220, 220, 220)
title.TextSize = 13
title.Font = Enum.Font.GothamBold
title.Parent = mainFrame

-- Nút Bật / Tắt bệ đỡ
local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(1, -20, 0, 42)
toggleBtn.Position = UDim2.new(0, 10, 0, 34)
toggleBtn.BackgroundColor3 = Color3.fromRGB(55, 40, 40)
toggleBtn.Text = "Bệ Đỡ Dưới Chân: TẮT"
toggleBtn.TextColor3 = Color3.fromRGB(255, 110, 110)
toggleBtn.TextSize = 13
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.Parent = mainFrame
Instance.new("UICorner", toggleBtn).CornerRadius = UDim.new(0, 6)

local isEnabled = false

toggleBtn.MouseButton1Click:Connect(function()
	isEnabled = not isEnabled
	toggleEvent:FireServer(isEnabled)

	if isEnabled then
		toggleBtn.Text = "Bệ Đỡ Dưới Chân: BẬT"
		toggleBtn.BackgroundColor3 = Color3.fromRGB(38, 60, 45)
		toggleBtn.TextColor3 = Color3.fromRGB(100, 255, 130)
	else
		toggleBtn.Text = "Bệ Đỡ Dưới Chân: TẮT"
		toggleBtn.BackgroundColor3 = Color3.fromRGB(55, 40, 40)
		toggleBtn.TextColor3 = Color3.fromRGB(255, 110, 110)
	end
end)

-- Tự reset nút về TẮT nếu nhân vật chết
LocalPlayer.CharacterAdded:Connect(function(char)
	local hum = char:WaitForChild("Humanoid")
	hum.Died:Connect(function()
		isEnabled = false
		toggleBtn.Text = "Bệ Đỡ Dưới Chân: TẮT"
		toggleBtn.BackgroundColor3 = Color3.fromRGB(55, 40, 40)
		toggleBtn.TextColor3 = Color3.fromRGB(255, 110, 110)
	end)
end)
