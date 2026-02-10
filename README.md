-- Snake: Final Edition with X and Restart
local Player = game.Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

if PlayerGui:FindFirstChild("SnakeFinal") then PlayerGui.SnakeFinal:Destroy() end

local ScreenGui = Instance.new("ScreenGui", PlayerGui)
ScreenGui.Name = "SnakeFinal"

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 450, 0, 450)
MainFrame.Position = UDim2.new(0.5, -225, 0.5, -225)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
MainFrame.Active = true
MainFrame.Draggable = true

-- КНОПКА X (Закрыть)
local CloseBtn = Instance.new("TextButton", MainFrame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 5)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
CloseBtn.TextColor3 = Color3.new(1, 1, 1)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)

-- КНОПКА RESTART
local RestartBtn = Instance.new("TextButton", MainFrame)
RestartBtn.Size = UDim2.new(0, 100, 0, 30)
RestartBtn.Position = UDim2.new(0, 140, 0, 10)
RestartBtn.Text = "RESTART"
RestartBtn.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
RestartBtn.TextColor3 = Color3.new(1, 1, 1)
RestartBtn.Font = Enum.Font.GothamBold

local GameBoard = Instance.new("Frame", MainFrame)
GameBoard.Size = UDim2.new(0, 300, 0, 300)
GameBoard.Position = UDim2.new(0, 10, 0, 80)
GameBoard.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
GameBoard.ClipsDescendants = true

local ScoreLabel = Instance.new("TextLabel", MainFrame)
ScoreLabel.Size = UDim2.new(0, 120, 0, 30); ScoreLabel.Position = UDim2.new(0, 10, 0, 10)
ScoreLabel.Text = "SCORE: 0"; ScoreLabel.TextColor3 = Color3.new(1,1,1); ScoreLabel.Font = "GothamBold"; ScoreLabel.BackgroundTransparency = 1

local snake = {}
local direction = Vector2.new(1, 0)
local apple = nil
local score = 0
local playing = true

local function spawnApple()
    if apple then apple:Destroy() end
    apple = Instance.new("Frame", GameBoard)
    apple.Size = UDim2.new(0, 18, 0, 18)
    apple.BackgroundColor3 = Color3.new(1, 0, 0)
    apple.Position = UDim2.new(0, math.random(0, 14) * 20 + 1, 0, math.random(0, 14) * 20 + 1)
    Instance.new("UICorner", apple).CornerRadius = UDim.new(1, 0)
end

local function reset()
    for _, v in pairs(snake) do v:Destroy() end
    snake = {}
    score = 0
    direction = Vector2.new(1, 0)
    for i = 3, 1, -1 do
        local part = Instance.new("Frame", GameBoard)
        part.Size = UDim2.new(0, 18, 0, 18)
        part.BackgroundColor3 = Color3.new(0, 1, 0)
        part.Position = UDim2.new(0, i * 20 + 1, 0, 101)
        table.insert(snake, part)
    end
    spawnApple()
    playing = true
    ScoreLabel.Text = "SCORE: 0"
end

RestartBtn.MouseButton1Click:Connect(reset)

-- Управление
local function createArrow(pos, text, dir)
    local b = Instance.new("TextButton", MainFrame)
    b.Size = UDim2.new(0, 40, 0, 40); b.Position = pos; b.Text = text
    b.BackgroundColor3 = Color3.fromRGB(60,60,60); b.TextColor3 = Color3.new(1,1,1)
    b.MouseButton1Click:Connect(function() 
        if dir == "U" and direction.Y == 0 then direction = Vector2.new(0, -1)
        elseif dir == "D" and direction.Y == 0 then direction = Vector2.new(0, 1)
        elseif dir == "L" and direction.X == 0 then direction = Vector2.new(-1, 0)
        elseif dir == "R" and direction.X == 0 then direction = Vector2.new(1, 0) end
    end)
end

createArrow(UDim2.new(0, 370, 0, 150), "↑", "U")
createArrow(UDim2.new(0, 370, 0, 230), "↓", "D")
createArrow(UDim2.new(0, 330, 0, 190), "←", "L")
createArrow(UDim2.new(0, 410, 0, 190), "→", "R")

reset()

task.spawn(function()
    while ScreenGui.Parent do
        if playing then
            local headPos = snake[1].Position
            local newX = headPos.X.Offset + (direction.X * 20)
            local newY = headPos.Y.Offset + (direction.Y * 20)
            
            if newX < 0 or newX >= 300 or newY < 0 or newY >= 300 then playing = false end
            for i = 2, #snake do if snake[i].Position == UDim2.new(0, newX, 0, newY) then playing = false end end
            
            if playing then
                local newPart = Instance.new("Frame", GameBoard)
                newPart.Size = UDim2.new(0, 18, 0, 18); newPart.BackgroundColor3 = Color3.new(0, 1, 0)
                newPart.Position = UDim2.new(0, newX, 0, newY)
                table.insert(snake, 1, newPart)
                
                if newPart.Position == apple.Position then
                    score = score + 1; ScoreLabel.Text = "SCORE: " .. score; spawnApple()
                else
                    snake[#snake]:Destroy(); table.remove(snake, #snake)
                end
            else
                ScoreLabel.Text = "GAME OVER!"
            end
        end
        task.wait(math.max(0.05, 0.18 - (score * 0.005)))
    end
end)
