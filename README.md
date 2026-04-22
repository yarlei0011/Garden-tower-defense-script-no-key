local Rayfield = loadstring(game:HttpGet('https://raw.githubusercontent.com/SiriusSoftwareLtd/Rayfield/main/source.lua'))()

local Window = Rayfield:CreateWindow({
    Name = "Meu Hub",
    Icon = 0,
    LoadingTitle = "Carregando...",
    LoadingSubtitle = "por SeuNome",
    
    ShowText = "Abrir Menu",
    Theme = "Default",
    
    ToggleUIKeybind = nil,
    
    DisableRayfieldPrompts = false,
    DisableBuildWarnings = false,

    ConfigurationSaving = {
        Enabled = true,
        FolderName = "MeuHub",
        FileName = "Config"
    },

    Discord = {
        Enabled = false,
        Invite = "",
        RememberJoins = true
    },

    KeySystem = false
})

-- =============================================
--              SUAS OPÇÕES AQUI
-- =============================================

local MainTab = Window:CreateTab("Principal", 4483362458)

local MainSection = MainTab:CreateSection("Controles")

-- Tick Speed
local TickSpeedButton = MainTab:CreateButton({
    Name = "Mudar Tick Speed (2)",
    Callback = function()
        local args = { 2 }
        game:GetService("ReplicatedStorage"):WaitForChild("RemoteFunctions"):WaitForChild("ChangeTickSpeed"):InvokeServer(unpack(args))
    end,
})

-- Variáveis para controle do Auto Skip
local autoSkipActive = false
local skipDelay = 0.5 -- Valor padrão

-- Slider para controlar velocidade do Auto Skip
local SkipSpeedSlider = MainTab:CreateSlider({
    Name = "Velocidade Auto Skip",
    Range = {0.1, 3},
    Increment = 0.1,
    Suffix = "s",
    CurrentValue = 0.5,
    Flag = "SkipSpeedFlag",
    Callback = function(Value)
        skipDelay = Value
    end,
})

-- Toggle Auto Skip Wave
local AutoSkipToggle = MainTab:CreateToggle({
    Name = "Auto Skip Wave",
    CurrentValue = false,
    Flag = "AutoSkipFlag",
    Callback = function(Value)
        autoSkipActive = Value
        
        if autoSkipActive then
            task.spawn(function()
                while autoSkipActive do
                    local args = { "y" }
                    game:GetService("ReplicatedStorage"):WaitForChild("RemoteFunctions"):WaitForChild("SkipWave"):InvokeServer(unpack(args))
                    task.wait(skipDelay)
                end
            end)
        end
    end,
})

local MainSection2 = MainTab:CreateSection("Upgrades")

-- Variáveis para controle do Auto Upgrade
local autoUpgradeActive = false
local upgradeDelay = 0.5 -- Valor padrão

-- Slider para controlar velocidade do Auto Upgrade
local UpgradeSpeedSlider = MainTab:CreateSlider({
    Name = "Velocidade Auto Upgrade",
    Range = {0.1, 3},
    Increment = 0.1,
    Suffix = "s",
    CurrentValue = 0.5,
    Flag = "UpgradeSpeedFlag",
    Callback = function(Value)
        upgradeDelay = Value
    end,
})

-- Toggle Auto Upgrade All
local AutoUpgradeToggle = MainTab:CreateToggle({
    Name = "Auto Upgrade All",
    CurrentValue = false,
    Flag = "AutoUpgradeFlag",
    Callback = function(Value)
        autoUpgradeActive = Value
        
        if autoUpgradeActive then
            task.spawn(function()
                while autoUpgradeActive do
                    game:GetService("ReplicatedStorage"):WaitForChild("RemoteFunctions"):WaitForChild("UpgradeAll"):InvokeServer()
                    task.wait(upgradeDelay)
                end
            end)
        end
    end,
})
