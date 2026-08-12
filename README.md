  -- Dùng hình cầu thay vì Mesh file
local function createSphere(offset, radius)
    local part = Instance.new("Part")
    part.Size = Vector3.new(radius, radius, radius) * 2
    part.Shape = Enum.PartType.Ball
    part.Position = torso.Position + offset
    part.Anchored = true
    part.CanCollide = false
    part.Color = torso.Color
    part.Material = Enum.Material.SmoothPlastic
    part.Parent = torso
    return part
end

-- Tạo 2 quả cầu làm ngực (tròn vo, không trứng)
createSphere(Vector3.new(-0.7, 0.5, -0.4), 1.2)
createSphere(Vector3.new(0.7, 0.5, -0.4), 1.2)
