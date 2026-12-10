local Lib = Instance.new("ScreenGui")
local UIS = game:GetService("UserInputService")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local Lighting = game:GetService("Lighting")
local player = Players.LocalPlayer
Lib.Name = "ScriptsHub_Mobile"
Lib.Parent = game:GetService("CoreGui")
Lib.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
-- ========== PURPLE GLOW TOGGLE ==========
local glowEnabled = true -- Default ON
-- ========== SOFT PURPLE GLOW EFFECTS ==========
-- Purple screen overlay (lighter tint)
local PurpleOverlay = Instance.new("Frame", Lib)
PurpleOverlay.Size = UDim2.new(1, 0, 1, 0)
PurpleOverlay.Position = UDim2.new(0, 0, 0, 0)
PurpleOverlay.BackgroundColor3 = Color3.fromRGB(180, 120, 255)
PurpleOverlay.BackgroundTransparency = 0.85
PurpleOverlay.ZIndex = 999
PurpleOverlay.BorderSizePixel = 0
PurpleOverlay.Visible = glowEnabled
-- Glow border around screen edges
local screenGlow = Instance.new("UIStroke", PurpleOverlay)
screenGlow.Thickness = 12
screenGlow.Color = Color3.fromRGB(210, 160, 255)
screenGlow.Transparency = 0.7
-- Bloom effect (soft glow)
local bloom = Lighting:FindFirstChildOfClass("BloomEffect")
if not bloom then
bloom = Instance.new("BloomEffect")
bloom.Name = "SoftGlow"
bloom.Intensity = 0.35
bloom.Size = 25
bloom.Threshold = 0.6
bloom.Parent = Lighting
end
bloom.Enabled = glowEnabled
-- Color correction (soft purple tint)
local colorCorrection = Lighting:FindFirstChildOfClass("ColorCorrectionEffect")
if not colorCorrection then
colorCorrection = Instance.new("ColorCorrectionEffect")
colorCorrection.Name = "SoftPurple"
colorCorrection.Saturation = 0.65
colorCorrection.TintColor = Color3.fromRGB(210, 170, 255)
colorCorrection.Parent = Lighting
end
colorCorrection.Enabled = glowEnabled
-- Subtle blur
local blur = Lighting:FindFirstChildOfClass("BlurEffect")
if not blur then
blur = Instance.new("BlurEffect")
blur.Name = "SoftHaze"
blur.Size = 2
blur.Parent = Lighting
end
blur.Enabled = glowEnabled
-- Function to toggle purpl
