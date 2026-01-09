-- CONFIGURE AQUI
local placeId = 109983668079237
local jobId = "bf1949d7-340b-4b8e-b99f-310a68100b57"

-- SCRIPT
local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer

pcall(function()
    TeleportService:TeleportToPlaceInstance(placeId, jobId, player)
end)
