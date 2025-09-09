-- Script de salvar localização e teleportar
-- Coloque em StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")

local savedPosition = nil -- Variável para guardar a posição

-- Função para salvar a posição do jogador
local function savePosition()
    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        savedPosition = player.Character.HumanoidRootPart.CFrame
        print("Localização salva:", savedPosition.Position)
    end
end

-- Função para teleportar para a posição salva
local function teleportToSaved()
    if savedPosition and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        player.Character.HumanoidRootPart.CFrame = savedPosition
        print("Teleportado para a posição salva!")
    else
        warn("Nenhuma localização salva ainda!")
    end
end

-- Atalhos de teclado:
-- Tecla "P" para salvar localização
-- Tecla "T" para teleportar para a localização salva
UserInputService.InputBegan:Connect(function(input, isProcessed)
    if isProcessed then return end

    if input.KeyCode == Enum.KeyCode.P then
        savePosition()
    elseif input.KeyCode == Enum.KeyCode.T then
        teleportToSaved()
    end
end)
