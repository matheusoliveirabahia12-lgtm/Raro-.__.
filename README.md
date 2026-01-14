-- SERVIÇOS
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera

local player = Players.LocalPlayer

-- CONFIGURAÇÕES
local MOSTRAR_HITBOX = true

local AIM_ASSIST_ATIVO = true
local DISTANCIA_MAX = 70
local FORCA_AIM = 0.06 -- força do aim assist

-- =========================
-- 📺 UI (MOSTRADOR)
-- =========================
local gui = Instance.new("ScreenGui")
gui.Name = "DebugAimUI"
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 220, 0, 110)
frame.Position = UDim2.new(0, 15, 0, 15)
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
frame.BackgroundTransparency = 0.2
frame.BorderSizePixel = 0
frame.Parent = gui

local corner = Instance.new("UICorner", frame)
corner.CornerRadius = UDim.new(0, 12)

local function criarTexto(y, texto)
	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -10, 0, 25)
	label.Position = UDim2.new(0, 5, 0, y)
	label.BackgroundTransparency = 1
	label.TextColor3 = Color3.new(1,1,1)
	label.Font = Enum.Font.Gotham
	label.TextSize = 14
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.Text = texto
	label.Parent = frame
	return label
end

local txtAim = criarTexto(5, "")
local txtForca = criarTexto(30, "")
local txtDist = criarTexto(55, "")
local txtHitbox = criarTexto(80, "")

-- =========================
-- 🔴 HITBOX (DEBUG)
-- =========================
local function criarHitbox(character)
	if not MOSTRAR_HITBOX then return end

	local hrp = character:FindFirstChild("HumanoidRootPart")
	if not hrp or hrp:FindFirstChild("DebugHitbox") then return end

	local box = Instance.new("BoxHandleAdornment")
	box.Name = "DebugHitbox"
	box.Adornee = hrp
	box.Size = hrp.Size + Vector3.new(1.5, 2, 1.5)
	box.Color3 = Color3.fromRGB(255, 0, 0)
	box.Transparency = 0.6
	box.AlwaysOnTop = true
	box.ZIndex = 10
	box.Parent = hrp
end

local function aplicarJogador(p)
	if p.Character then
		criarHitbox(p.Character)
	end
	p.CharacterAdded:Connect(criarHitbox)
end

for _, p in pairs(Players:GetPlayers()) do
	aplicarJogador(p)
end

Players.PlayerAdded:Connect(aplicarJogador)

-- =========================
-- 🎯 AIM ASSIST
-- =========================
RunService.RenderStepped:Connect(function()
	-- Atualiza UI
	txtAim.Text = "Aim Assist: " .. (AIM_ASSIST_ATIVO and "ON" or "OFF")
	txtForca.Text = "Força do Aim: " .. tostring(FORCA_AIM)
	txtDist.Text = "Distância Máx: " .. DISTANCIA_MAX
	txtHitbox.Text = "Hitbox: " .. (MOSTRAR_HITBOX and "VISÍVEL" or "OFF")

	if not AIM_ASSIST_ATIVO then return end

	local char = player.Character
	if not char or not char:FindFirstChild("HumanoidRootPart") then return end

	local root = char.HumanoidRootPart
	local alvoMaisProximo = nil
	local menorDistancia = DISTANCIA_MAX

	for _, other in pairs(Players:GetPlayers()) do
		if other ~= player and other.Character and other.Character:FindFirstChild("HumanoidRootPart") then
			local hrp = other.Character.HumanoidRootPart
			local dist = (root.Position - hrp.Position).Magnitude

			if dist < menorDistancia then
				menorDistancia = dist
				alvoMaisProximo = hrp
			end
		end
	end

	if alvoMaisProximo then
		Camera.CFrame = Camera.CFrame:Lerp(
			CFrame.new(Camera.CFrame.Position, alvoMaisProximo.Position),
			FORCA_AIM
		)
	end
end)
