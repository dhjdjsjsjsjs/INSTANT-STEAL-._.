-- CONFIGURE AQUI
local placeId = 109983668079237
local jobId = "4953bc94-8398-48fc-8222-3c6cbccbab64"

-- SCRIPT
local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer

TeleportService:TeleportToPlaceInstance(placeId, jobId, player)
