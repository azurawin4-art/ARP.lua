-- speedhack.lua
local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

while wait() do
    humanoid.WalkSpeed = 100 -- Speed x5
    humanoid.JumpPower = 100 -- Jump Power x5
end
