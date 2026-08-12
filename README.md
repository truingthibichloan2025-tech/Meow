-- ===== SCRIPT NGỰC MÔNG SIÊU BỰ =====
local player = game:GetService("Players").LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local torso = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")

if not torso then
    warn("Không tìm thấy torso!")
    return
end

local function createMesh(meshId, offset, scale)
    local mesh = Instance.new("SpecialMesh")
    mesh.MeshId = meshId
    mesh.Offset = offset or Vector3.new(0, 0, 0)
    mesh.Scale = scale or Vector3.new(1, 1, 1)
    mesh.Parent = torso
    return mesh
end

-- ===== NGỰC SIÊU BỰ =====
createMesh("rbxassetid://132922517258698", Vector3.new(-0.7, 0.6, -0.5), Vector3.new(2, 2, 2))
createMesh("rbxassetid://85193503766229", Vector3.new(0.7, 0.6, -0.5), Vector3.new( 2, 2, 2))

-- ===== MÔNG SIÊU BỰ =====
createMesh("rbxassetid://6349489786", Vector3.new(-0.6, -0.7, 0.8), Vector3.new(2, 2, 2))
createMesh("rbxassetid://6349489786", Vector3.new(0.6, -0.7, 0.8), Vector3.new(2, 2,2))
