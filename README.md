-- Carregando a biblioteca de interface
local OrionLib = loadstring(game:HttpGet(('https://raw.githubusercontent.com/jensonh02/OrionLib/main/source.lua')))()

-- Criando a Janela
local Window = OrionLib:MakeWindow({
    Name = "MM2 Learning Hub", 
    HidePremium = false, 
    SaveConfig = false, 
    IntroText = "Iniciando Hub..."
})

-- 1. CONFIGURAÇÕES (Corrigido: local Settings)
local Settings = {
    AutoFarm = false,
    WalkSpeed = 16,
    HitboxSize = 2
}

-- 2. SERVIÇOS
local Players = game:GetService("Players")
local lp = Players.LocalPlayer

-- 3. FUNÇÃO PARA PEGAR MOEDA (Corrigido: local d)
local function getCoin()
    local target = nil
    local dist = math.huge
    for _, v in pairs(workspace:GetDescendants()) do
        if (v.Name == "CoinContainer" or v.Name == "CoinVisual") and v:FindFirstChild("TouchInterest") then
            local d = lp:DistanceFromCharacter(v.Parent.Position)
            if d < dist then
                dist = d
                target = v.Parent
            end
        end
    end
    return target
end

-- 4. INTERFACE (Abas e Botões)
local MainTab = Window:MakeTab({
    Name = "Farm & Moves",
    Icon = "rbxassetid://4483345998"
})

MainTab:AddToggle({
    Name = "Enable Auto-Farm",
    Default = false,
    Callback = function(Value)
        Settings.AutoFarm = Value
    end
})

MainTab:AddSlider({
    Name = "WalkSpeed",
    Min = 16,
    Max = 150,
    Default = 16,
    Callback = function(Value)
        Settings.WalkSpeed = Value
    end
})

MainTab:AddSlider({
    Name = "Hitbox Size",
    Min = 2,
    Max = 30,
    Default = 2,
    Increment = 1,
    Callback = function(Value)
        Settings.HitboxSize = Value
    end
})

-- 5. LOOP DE EXECUÇÃO
task.spawn(function()
    while true do
        task.wait(0.1)
        
        -- Lógica do Auto-Farm
        if Settings.AutoFarm then
            local coin = getCoin()
            if lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") and coin then
                lp.Character.HumanoidRootPart.CFrame = coin.CFrame
            end
        end
        
        -- Lógica da Velocidade
        if lp.Character and lp.Character:FindFirstChild("Humanoid") then
            lp.Character.Humanoid.WalkSpeed = Settings.WalkSpeed
        end
    end
end)

-- Inicializa a interface
OrionLib:Init()
