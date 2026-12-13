-- Gui to Lua
-- Version: 3.2

-- Instances:

local ScreenGui = Instance.new("ScreenGui")
local main = Instance.new("Frame")
local name = Instance.new("TextLabel")
local ImageLabel = Instance.new("ImageLabel")
local Clear = Instance.new("TextButton")
local TextBox = Instance.new("TextBox")
local Execute = Instance.new("TextButton")
local TextBox_2 = Instance.new("TextBox")
local login = Instance.new("Frame")
local login_2 = Instance.new("TextButton")
local name_2 = Instance.new("TextLabel")
local ImageLabel_2 = Instance.new("ImageLabel")
local ImageLabel_3 = Instance.new("ImageLabel")
local TextLabel = Instance.new("TextLabel")
local TextLabel_2 = Instance.new("TextLabel")

--Properties:

ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

main.Name = "main"
main.Parent = ScreenGui
main.Active = true
main.BackgroundColor3 = Color3.fromRGB(13, 17, 26)
main.BorderColor3 = Color3.fromRGB(6, 44, 75)
main.BorderSizePixel = 3
main.Position = UDim2.new(0.216758996, 0, 0.169426754, 0)
main.Size = UDim2.new(0, 408, 0, 558)
main.Visible = false

name.Name = "name"
name.Parent = main
name.BackgroundColor3 = Color3.fromRGB(42, 85, 116)
name.BorderColor3 = Color3.fromRGB(6, 44, 75)
name.BorderSizePixel = 3
name.Position = UDim2.new(0, 0, -0.0534410924, 0)
name.Size = UDim2.new(0, 408, 0, 29)
name.Font = Enum.Font.SourceSans
name.Text = "         SeaSS - hydrated executor"
name.TextColor3 = Color3.fromRGB(186, 186, 186)
name.TextSize = 25.000
name.TextXAlignment = Enum.TextXAlignment.Left

ImageLabel.Parent = name
ImageLabel.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ImageLabel.BackgroundTransparency = 1.000
ImageLabel.BorderColor3 = Color3.fromRGB(0, 0, 0)
ImageLabel.BorderSizePixel = 0
ImageLabel.Position = UDim2.new(0, 0, -0.0534410924, 0)
ImageLabel.Size = UDim2.new(0, 35, 0, 29)
ImageLabel.Image = "rbxassetid://133078235"

Clear.Name = "Clear"
Clear.Parent = main
Clear.BackgroundColor3 = Color3.fromRGB(46, 81, 79)
Clear.BorderColor3 = Color3.fromRGB(5, 34, 59)
Clear.BorderSizePixel = 3
Clear.Position = UDim2.new(0.683823526, 0, 0.538862407, 0)
Clear.Size = UDim2.new(0, 119, 0, 33)
Clear.Font = Enum.Font.SourceSans
Clear.Text = "Clear"
Clear.TextColor3 = Color3.fromRGB(0, 0, 0)
Clear.TextSize = 20.000

TextBox.Parent = main
TextBox.BackgroundColor3 = Color3.fromRGB(4, 165, 160)
TextBox.BorderColor3 = Color3.fromRGB(67, 95, 95)
TextBox.BorderSizePixel = 3
TextBox.Position = UDim2.new(0.0210484527, 0, 0.016418457, 0)
TextBox.Size = UDim2.new(0, 390, 0, 278)
TextBox.ClearTextOnFocus = false
TextBox.Font = Enum.Font.Unknown
TextBox.PlaceholderColor3 = Color3.fromRGB(171, 171, 171)
TextBox.PlaceholderText = "----> Place yo require here"
TextBox.Text = ""
TextBox.TextColor3 = Color3.fromRGB(0, 0, 0)
TextBox.TextSize = 15.000
TextBox.TextWrapped = true
TextBox.TextXAlignment = Enum.TextXAlignment.Left
TextBox.TextYAlignment = Enum.TextYAlignment.Top

Execute.Name = "Execute"
Execute.Parent = main
Execute.BackgroundColor3 = Color3.fromRGB(46, 81, 79)
Execute.BorderColor3 = Color3.fromRGB(5, 34, 59)
Execute.BorderSizePixel = 3
Execute.Position = UDim2.new(0.0196078438, 0, 0.538862407, 0)
Execute.Size = UDim2.new(0, 126, 0, 33)
Execute.Font = Enum.Font.SourceSans
Execute.Text = "Execute"
Execute.TextColor3 = Color3.fromRGB(0, 0, 0)
Execute.TextSize = 20.000

TextBox_2.Parent = main
TextBox_2.BackgroundColor3 = Color3.fromRGB(4, 165, 160)
TextBox_2.BorderColor3 = Color3.fromRGB(67, 95, 95)
TextBox_2.BorderSizePixel = 3
TextBox_2.ClipsDescendants = true
TextBox_2.Position = UDim2.new(0.0112445308, 0, 0.609716952, 0)
TextBox_2.Size = UDim2.new(0, 398, 0, 210)
TextBox_2.ClearTextOnFocus = false
TextBox_2.Font = Enum.Font.Unknown
TextBox_2.MultiLine = true
TextBox_2.PlaceholderColor3 = Color3.fromRGB(171, 171, 171)
TextBox_2.PlaceholderText = "easter egg time!!!!!"
TextBox_2.Text = "require(15267263357).V11(\"k00pgui V11\")\nrequire(14940596979).fat(\"temfatguiv21\") (password is teamfatguiv19easter)\nrequire(114622907814292):Hload(\"happy hub SS\")\nrequire(71485927162244):stigma(\"stigma ultimate\")\nrequire(4694654493).load(\"kick player GUI\")\nrequire(7634392335)(\"Infinite Yield\")\nrequire(10557341183).alert(\"Victim\", \"message here\")\nrequire(14572394952)(\"Dex Explorer\")\nrequire(93444499562289).DE(\"Grab Knife V4\")\nrequire(0x455ADC14802E).BubbleChat(\"chatbypass\")\nrequire(8222129769).youareanidiot(\"Victim\")\nrequire(3436957371):r6(\"R6 script\")\nrequire(4665394711).load(\"Server admin R6\")"
TextBox_2.TextColor3 = Color3.fromRGB(0, 0, 0)
TextBox_2.TextSize = 15.000
TextBox_2.TextWrapped = true
TextBox_2.TextYAlignment = Enum.TextYAlignment.Top

login.Name = "login"
login.Parent = ScreenGui
login.Active = true
login.BackgroundColor3 = Color3.fromRGB(13, 17, 26)
login.BorderColor3 = Color3.fromRGB(6, 44, 75)
login.BorderSizePixel = 3
login.Position = UDim2.new(0.222299173, 0, 0.155414015, 0)
login.Size = UDim2.new(0, 408, 0, 467)

login_2.Name = "login"
login_2.Parent = login
login_2.BackgroundColor3 = Color3.fromRGB(46, 81, 79)
login_2.BorderColor3 = Color3.fromRGB(5, 34, 59)
login_2.BorderSizePixel = 3
login_2.Position = UDim2.new(0.0808823556, 0, 0.656321645, 0)
login_2.Size = UDim2.new(0, 342, 0, 55)
login_2.Font = Enum.Font.SourceSans
login_2.Text = "Check for backdoor"
login_2.TextColor3 = Color3.fromRGB(0, 0, 0)
login_2.TextSize = 20.000

name_2.Name = "name"
name_2.Parent = login
name_2.BackgroundColor3 = Color3.fromRGB(42, 85, 116)
name_2.BorderColor3 = Color3.fromRGB(6, 44, 75)
name_2.BorderSizePixel = 3
name_2.Position = UDim2.new(0, 0, -0.0749464631, 0)
name_2.Size = UDim2.new(0, 408, 0, 29)
name_2.Font = Enum.Font.SourceSans
name_2.Text = "         SeaSS - hydrated executor"
name_2.TextColor3 = Color3.fromRGB(186, 186, 186)
name_2.TextSize = 25.000
name_2.TextXAlignment = Enum.TextXAlignment.Left

ImageLabel_2.Parent = login
ImageLabel_2.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ImageLabel_2.BackgroundTransparency = 1.000
ImageLabel_2.BorderColor3 = Color3.fromRGB(0, 0, 0)
ImageLabel_2.BorderSizePixel = 0
ImageLabel_2.Position = UDim2.new(0, 0, -0.0749464631, 0)
ImageLabel_2.Size = UDim2.new(0, 35, 0, 29)
ImageLabel_2.Image = "rbxassetid://133078235"

ImageLabel_3.Parent = login
ImageLabel_3.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ImageLabel_3.BackgroundTransparency = 1.000
ImageLabel_3.BorderColor3 = Color3.fromRGB(0, 0, 0)
ImageLabel_3.BorderSizePixel = 0
ImageLabel_3.Position = UDim2.new(0, 0, 0.0128479656, 0)
ImageLabel_3.Size = UDim2.new(0, 408, 0, 290)
ImageLabel_3.Image = "rbxassetid://3295124627"

TextLabel.Parent = login
TextLabel.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
TextLabel.BackgroundTransparency = 1.000
TextLabel.BorderColor3 = Color3.fromRGB(0, 0, 0)
TextLabel.BorderSizePixel = 0
TextLabel.Position = UDim2.new(0.254901975, 0, 0.892933607, 0)
TextLabel.Size = UDim2.new(0, 200, 0, 50)
TextLabel.Font = Enum.Font.SourceSans
TextLabel.Text = "Made by creitinho001!"
TextLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TextLabel.TextScaled = true
TextLabel.TextSize = 20.000
TextLabel.TextWrapped = true

TextLabel_2.Parent = login
TextLabel_2.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
TextLabel_2.BackgroundTransparency = 1.000
TextLabel_2.BorderColor3 = Color3.fromRGB(0, 0, 0)
TextLabel_2.BorderSizePixel = 0
TextLabel_2.Position = UDim2.new(0.279411763, 0, 0.790149868, 0)
TextLabel_2.Size = UDim2.new(0, 179, 0, 24)
TextLabel_2.Font = Enum.Font.SourceSans
TextLabel_2.Text = "only works in backdoored games!"
TextLabel_2.TextColor3 = Color3.fromRGB(255, 255, 255)
TextLabel_2.TextScaled = true
TextLabel_2.TextSize = 20.000
TextLabel_2.TextWrapped = true

-- Scripts:

local function UJKKTHS_fake_script() -- main.LocalScript
	local script = Instance.new('LocalScript', main)


	local Frame = script.Parent.Parent

	script.Parent.MouseButton1Click:Connect(function()
		Frame.Visible = true
	end)
end
coroutine.wrap(UJKKTHS_fake_script)()
local function EWLQU_fake_script() -- name.Smooth GUI Dragging
	local script = Instance.new('LocalScript', name)

	local UserInputService = game:GetService("UserInputService")
	local TweenService = game:GetService("TweenService")

	local barraTitulo = script.Parent -- TextLabel "justa SS"
	local mainFrame = barraTitulo.Parent -- Frame principal que guarda tudo

	local arrastando = false
	local dragInput, mouse
