-- 👤 Stalker5 - Bem Raro + Resto igual

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Debris = game:GetService("Debris")

local player = Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")
local humanoid = char:WaitForChild("Humanoid")
local camera = Workspace.CurrentCamera

local images = {
    "rbxassetid://117555949177010",
    "rbxassetid://117693738162384",
    "rbxassetid://127803001168102",
    "rbxassetid://72001283472257",
    "rbxassetid://106205359037024"
}

local SPAWN_SOUND = "rbxassetid://85765588267110"

local current = nil
local music = nil
local achievementGiven = false

local function giveAchievement()
    if achievementGiven then return end
    achievementGiven = true

    local achievementGiver = loadstring(game:HttpGet(
        "https://raw.githubusercontent.com/RegularVynixu/Utilities/main/Doors/Custom%20Achievements/Source.lua"
    ))()

    achievementGiver({
        Title = "YELLING'S WONT STOP...",
        Desc = "You survived yelling creature",
        Reason = "I h&t= y&ou",
        Image = "rbxassetid://99854480974574"
    })
end

local function spawn()
    if current then current:Destroy() end
    if music then music:Stop() end

    local part = Instance.new("Part")
    part.Name = "NovaEntidade"
    part.Size = Vector3.new(9, 12, 0.2)
    part.Transparency = 1
    part.Anchored = true
    part.CanCollide = false
    part.Parent = Workspace

    for _, face in pairs(Enum.NormalId:GetEnumItems()) do
        local d = Instance.new("Decal")
        d.Texture = images[1]
        d.Face = face
        d.Parent = part
    end

    part.CFrame = hrp.CFrame * CFrame.new(0, 3, 20)
    current = part

    music = Instance.new("Sound", Workspace)
    music.SoundId = SPAWN_SOUND
    music.Volume = 3.5
    music.PlaybackSpeed = 0.30
    music.Looped = false
    music:Play()

    print("Nova entidade apareceu!")

    music.Ended:Connect(function()
        if current then
            current:Destroy()
            current = nil
        end
        if music then music:Stop() end
        giveAchievement()
        print("Som acabou → sumiu + conquista!")
    end)

    -- Sempre te olhando
    task.spawn(function()
        while part.Parent do
            part.CFrame = CFrame.new(part.Position, camera.CFrame.Position)
            task.wait(0.03)
        end
    end)

    -- Troca de imagem
    task.spawn(function()
        for i = 2, #images do
            task.wait(0.6)
            if not part.Parent then return end

            for _, d in pairs(part:GetChildren()) do
                if d:IsA("Decal") then
                    d.Texture = images[i]
                end
            end
        end

        task.wait(2)
        if not part.Parent then return end

        print("Indo atrás!")

        while part.Parent do
            local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
            if root then
                local dir = (root.Position - part.Position)
                if dir.Magnitude > 0.5 then
                    dir = dir.Unit
                    part.CFrame = CFrame.new(part.Position + dir * 10 * 0.05, root.Position)
                end

                if (part.Position - root.Position).Magnitude < 8 then
                    humanoid:TakeDamage(30)
                    part:Destroy()
                    current = nil
                    if music then music:Stop() end
                    giveAchievement()
                    break
                end
            end
            task.wait(0.03)
        end
    end)
end

-- Spawn aleatório BEM RARO
task.spawn(function()
    while true do
        task.wait(math.random(120, 240)) -- bem raro (2 a 4 minutos)
        if math.random(1, 6) == 1 then
            spawn()
        end
    end
end)

player.Chatted:Connect(function(msg)
    if msg:lower() == "/stalker5" then
        spawn()
    end
end)

print("✅ Stalker5 (bem raro)!")
print("Use /stalker5")
