local player = game.Players.LocalPlayer
local rs = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local DashPower = 100
local cooldownTime = 1
local maxDashCount = 2
local dashCount = 0
local lastJumpTime = 0
local maxJumpInterval = 0.35

local function setupCharacter(char)
	local humanoid = char:WaitForChild("Humanoid")
	local hrp = char:WaitForChild("HumanoidRootPart")

	local cooldown = false

	local function getMoveDirection()
		local dir = humanoid.MoveDirection
		if dir.Magnitude > 0 then
			return dir.Unit
		end
		return nil
	end

	local function isOnGround()
		return humanoid.FloorMaterial ~= Enum.Material.Air
	end

	-- Detectar input de pulo
	UserInputService.JumpRequest:Connect(function()
		if cooldown then return end

		local moveDir = getMoveDirection()
		if not moveDir then return end

		-- Permitir dash se estiver no ar ou no chão, mas não parado
		if isOnGround() or (not isOnGround()) then
			-- válido para dash
		else
			return
		end

		local now = tick()

		-- Sequência de dashes por pulos rápidos
		if now - lastJumpTime <= maxJumpInterval then
			dashCount = dashCount + 1
		else
			dashCount = 1
		end
		lastJumpTime = now

		if dashCount > maxDashCount then return end

		-- Executar dash
		local anim = Instance.new("Animation")
		anim.AnimationId = "rbxassetid://15998569771"
		local track = humanoid:LoadAnimation(anim)
		track:Play()

		rs:WaitForChild("Remotes"):WaitForChild("Effects"):WaitForChild("JumpDashFX"):FireServer(char, "F")

		local bv = Instance.new("BodyVelocity")
		bv.MaxForce = Vector3.new(1e6, 1e5, 1e6)
		bv.Velocity = moveDir * DashPower + Vector3.new(0, 10, 0)
		bv.P = 1250
		bv.Parent = hrp

		task.delay(0.3, function()
			bv:Destroy()
		end)

		if dashCount == maxDashCount then
			cooldown = true
			task.delay(cooldownTime, function()
				cooldown = false
				dashCount = 0
			end)
		end
	end)
end

if player.Character then
	setupCharacter(player.Character)
end
player.CharacterAdded:Connect(setupCharacter)
