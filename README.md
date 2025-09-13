local player = game.Players.LocalPlayer
local leaderstats = player:WaitForChild("leaderstats")

local kills = leaderstats:WaitForChild("Kills")
local totalKills = leaderstats:WaitForChild("TotalKills")

kills.Value = 999
totalKills.Value = 9999
