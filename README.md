-- ==========================================
-- 🔥 DARKX HUB – BLOX FRUITS (FAST BOAT 900 + BOT + GERENCIAMENTO + ESP BOX/VIDA/NOME)
-- Layout: Fluent / Banana Cat Style (Dark Red)
-- Compatível com Mobile (Delta/Fluxus/Codex) & PC
-- ==========================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local HttpService = game:GetService("HttpService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VirtualUser = game:GetService("VirtualUser")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local ParentGui = (gethui and gethui()) or CoreGui
if ParentGui:FindFirstChild("DARKX_HUB") then
    ParentGui:FindFirstChild("DARKX_HUB"):Destroy()
end

-- ==========================================
-- KEYS E CONTROLE DE USUÁRIOS REMOVIDOS
-- ==========================================
local OWNER_KEY = "100k"
local USER_KEY  = "10k"

local RevokeAllUsers = false

-- Adicione aqui o UserId (número) ou o Nick exato de quem você quiser remover da key 10k
local RevokedUsers = {
    -- Exemplo: [123456789] = true,
    -- Exemplo: ["NickDaPessoa"] = true,
}

local function IsUserRevoked(plr)
    if not plr or plr == LocalPlayer then return false end
    if RevokeAllUsers then return true end
    if RevokedUsers[plr.UserId] == true then return true end
    if RevokedUsers[plr.Name] == true then return true end
    return false
end

-- ==========================================
-- CONFIGURAÇÃO E ESTADO GLOBAL
-- ==========================================
local ConfigFile = "DarkXHub_Config.json"
local DefaultConfig = {
    KillAura = false, KillAuraRange = 35, PureDamage = false,
    KillAuraFlintlock = false, DualFlintlock = false,
    AutoAim = false, AimLock = false, SilentAim = false,
    AutoCombo = false, AutoSkills = false, AutoBounty = false,
    AutoFollowPlayer = false, FollowTargetName = "Nenhum", FollowDistance = 8,
    PlayerESP = false, Tracers = false, HighlightPlayers = false,
    ESPBox = false, ESPHealth = false, ESPName = false,
    AutoDodge = false, AntiStun = false,
    DetectPlayers = false, PvPAreaESP = false, BountyChecker = false,
    DistanceChecker = false, TargetSelector = "Mais Próximo",
    AutoEquipFlintlock = false, AutoEquipDual = false,
    AutoEquipSword = false, AutoEquipFruit = false, StartPVP = false,

    -- Quest System
    AutoQuest = false,
    AutoLevelDetection = true,
    AutoSelectQuest = true,
    AutoAcceptQuest = true,
    AutoFarmQuest = true,
    AutoUpdateQuest = true,

    -- Farm & Material System
    AutoFarmLevel = false, AutoFarmNPC = false,
    AutoFarmMaterial = false, SelectedMaterial = "Scrap Metal",
    CrossSeaMaterialAssist = true,
    SelectedIsland = "Auto (Ilha Atual)",
    AutoMastery = false, AutoFruitMastery = false, AutoSwordMastery = false,
    AutoGunMastery = false, AutoMeleeMastery = false, FarmBoss = false,
    AutoRaid = false, AutoCollectFruits = false, AutoCollectChests = false,
    FarmMethod = "Acima do Mob", SelectedSkills = "Z, X, C",
    FarmMode = "Level", SelectedEnemy = "Auto", SelectedWeapon = "Melee",
    FarmDistance = 14, TweenSpeed = 160, BringMobsDistance = 250, BringMobs = true,
    BypassMode = true,
    AttackSpeed = "Fast Attack [Risk]",
    AutoKen = false, AutoHaki = true, AutoV3 = false, AutoV4 = false,
    FlintlockFarm = false, DualFlintlockFarm = false, AutoShootNPC = false,
    AutoEquipGun = false, GunMasteryFarm = false, GunAimNPC = false,
    FruitESP = false, AutoCollectFruit = false, FruitFinder = false,
    FruitStorage = false, FruitNotifications = false,

    -- Bot System
    AutoBot = false,
    BotMode = "Farm & Caça",
    BotAntiAFK = true,
    BotAutoAttack = true,
    BotRadius = 180,

    -- Gerenciamento
    ManageTargetName = "Nenhum",

    -- Boat & Player System
    FastBoat = false, BoatSpeed = 250,
    WalkSpeed = 16, JumpPower = 50, InfiniteJump = false,
    Fly = false, Noclip = false, TeleportTarget = "Spawn",
    Massinha = false, StretchScreen = false, FPSBoost = false,
    RemoveTextures = false, ReduceEffects = false, AntiLag = false,
    PerformanceMode = false
}

local State = {}
for k, v in pairs(DefaultConfig) do State[k] = v end
local UIElements = {}

-- ==========================================
-- PALETA DE CORES (PRETO E VERMELHO)
-- ==========================================
local Theme = {
    BgMain = Color3.fromRGB(14, 14, 16),
    BgSidebar = Color3.fromRGB(18, 18, 21),
    BgCard = Color3.fromRGB(24, 24, 28),
    Accent = Color3.fromRGB(220, 25, 45),
    AccentDark = Color3.fromRGB(130, 15, 28),
    TextPrimary = Color3.fromRGB(245, 245, 245),
    TextSecondary = Color3.fromRGB(150, 150, 160),
    ToggleOff = Color3.fromRGB(45, 45, 52),
    Border = Color3.fromRGB(38, 38, 44)
}

-- ==========================================
-- CONSTRUÇÃO DA INTERFACE (GUI)
-- ==========================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "DARKX_HUB"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = ParentGui

local NotifyHolder = Instance.new("Frame", ScreenGui)
NotifyHolder.Name = "Notifications"
NotifyHolder.Size = UDim2.new(0, 290, 1, -20)
NotifyHolder.Position = UDim2.new(1, -300, 0, 10)
NotifyHolder.BackgroundTransparency = 1
NotifyHolder.ZIndex = 50

local NotifyLayout = Instance.new("UIListLayout", NotifyHolder)
NotifyLayout.VerticalAlignment = Enum.VerticalAlignment.Bottom
NotifyLayout.Padding = UDim.new(0, 8)

local LastNotifyClock = {}
local function Notify(title, text, isError)
    local key = title .. ":" .. text
    local now = os.clock()
    if LastNotifyClock[key] and (now - LastNotifyClock[key]) < 4 then
        return
    end
    LastNotifyClock[key] = now

    local Card = Instance.new("Frame", NotifyHolder)
    Card.Size = UDim2.new(1, 0, 0, 64)
    Card.BackgroundColor3 = Theme.BgSidebar
    Card.BorderSizePixel = 0
    Card.ZIndex = 55
    Instance.new("UICorner", Card).CornerRadius = UDim.new(0, 8)

    local Stroke = Instance.new("UIStroke", Card)
    Stroke.Color = isError and Color3.fromRGB(255, 60, 60) or Theme.Accent
    Stroke.Thickness = 1.2

    local Bar = Instance.new("Frame", Card)
    Bar.Size = UDim2.new(0, 4, 1, -12)
    Bar.Position = UDim2.new(0, 6, 0, 6)
    Bar.BackgroundColor3 = isError and Color3.fromRGB(255, 60, 60) or Theme.Accent
    Bar.BorderSizePixel = 0
    Bar.ZIndex = 56
    Instance.new("UICorner", Bar).CornerRadius = UDim.new(1, 0)

    local Ttl = Instance.new("TextLabel", Card)
    Ttl.Size = UDim2.new(1, -22, 0, 20)
    Ttl.Position = UDim2.new(0, 16, 0, 6)
    Ttl.BackgroundTransparency = 1
    Ttl.Font = Enum.Font.GothamBold
    Ttl.Text = title
    Ttl.TextColor3 = isError and Color3.fromRGB(255, 90, 90) or Theme.TextPrimary
    Ttl.TextSize = 13
    Ttl.TextXAlignment = Enum.TextXAlignment.Left
    Ttl.ZIndex = 56

    local Desc = Instance.new("TextLabel", Card)
    Desc.Size = UDim2.new(1, -22, 0, 32)
    Desc.Position = UDim2.new(0, 16, 0, 26)
    Desc.BackgroundTransparency = 1
    Desc.Font = Enum.Font.Gotham
    Desc.Text = text
    Desc.TextColor3 = Theme.TextSecondary
    Desc.TextSize = 11
    Desc.TextWrapped = true
    Desc.TextXAlignment = Enum.TextXAlignment.Left
    Desc.ZIndex = 56

    task.delay(3.5, function()
        if Card and Card.Parent then
            TweenService:Create(Card, TweenInfo.new(0.3), {BackgroundTransparency = 1}):Play()
            task.wait(0.3)
            Card:Destroy()
        end
    end)
end

-- ==========================================
-- TELA DE KEY (SEM DICA DA SENHA EMBAIXO)
-- ==========================================
local KeyFrame = Instance.new("Frame", ScreenGui)
KeyFrame.Name = "KeySystem"
KeyFrame.Size = UDim2.new(0, 340, 0, 185)
KeyFrame.Position = UDim2.new(0.5, -170, 0.5, -92)
KeyFrame.BackgroundColor3 = Theme.BgMain
KeyFrame.BorderSizePixel = 0
KeyFrame.ZIndex = 30
Instance.new("UICorner", KeyFrame).CornerRadius = UDim.new(0, 10)
local KeyStroke = Instance.new("UIStroke", KeyFrame)
KeyStroke.Color = Theme.Accent
KeyStroke.Thickness = 1.4

local KeyTitle = Instance.new("TextLabel", KeyFrame)
KeyTitle.Size = UDim2.new(1, -24, 0, 28)
KeyTitle.Position = UDim2.new(0, 12, 0, 14)
KeyTitle.BackgroundTransparency = 1
KeyTitle.Font = Enum.Font.GothamBlack
KeyTitle.Text = "🔐 DARKX HUB"
KeyTitle.TextColor3 = Theme.TextPrimary
KeyTitle.TextSize = 15
KeyTitle.ZIndex = 31

local KeySub = Instance.new("TextLabel", KeyFrame)
KeySub.Size = UDim2.new(1, -24, 0, 22)
KeySub.Position = UDim2.new(0, 12, 0, 44)
KeySub.BackgroundTransparency = 1
KeySub.Font = Enum.Font.Gotham
KeySub.Text = "Insira sua key para continuar:"
KeySub.TextColor3 = Theme.TextSecondary
KeySub.TextSize = 12
KeySub.ZIndex = 31

local KeyInput = Instance.new("TextBox", KeyFrame)
KeyInput.Size = UDim2.new(1, -36, 0, 38)
KeyInput.Position = UDim2.new(0, 18, 0, 74)
KeyInput.BackgroundColor3 = Theme.BgCard
KeyInput.Font = Enum.Font.GothamBold
KeyInput.PlaceholderText = "Digite a key..."
KeyInput.Text = ""
KeyInput.TextColor3 = Theme.TextPrimary
KeyInput.TextSize = 14
KeyInput.ClearTextOnFocus = false
KeyInput.ZIndex = 31
Instance.new("UICorner", KeyInput).CornerRadius = UDim.new(0, 7)
local KeyInputStroke = Instance.new("UIStroke", KeyInput)
KeyInputStroke.Color = Theme.Border
KeyInputStroke.Thickness = 1.2

local SubmitKeyBtn = Instance.new("TextButton", KeyFrame)
SubmitKeyBtn.Size = UDim2.new(1, -36, 0, 38)
SubmitKeyBtn.Position = UDim2.new(0, 18, 0, 124)
SubmitKeyBtn.BackgroundColor3 = Theme.Accent
SubmitKeyBtn.Font = Enum.Font.GothamBold
SubmitKeyBtn.Text = "ENTRAR"
SubmitKeyBtn.TextColor3 = Theme.TextPrimary
SubmitKeyBtn.TextSize = 13
SubmitKeyBtn.ZIndex = 31
Instance.new("UICorner", SubmitKeyBtn).CornerRadius = UDim.new(0, 7)

-- ==========================================
-- JANELA PRINCIPAL DO HUB
-- ==========================================
local FloatBtn = Instance.new("TextButton", ScreenGui)
FloatBtn.Name = "FloatToggle"
FloatBtn.Size = UDim2.new(0, 48, 0, 48)
FloatBtn.Position = UDim2.new(0, 18, 0.5, -24)
FloatBtn.BackgroundColor3 = Theme.BgMain
FloatBtn.Text = "DX"
FloatBtn.Font = Enum.Font.GothamBlack
FloatBtn.TextColor3 = Theme.Accent
FloatBtn.TextSize = 16
FloatBtn.Visible = false
Instance.new("UICorner", FloatBtn).CornerRadius = UDim.new(0, 12)
local FloatStroke = Instance.new("UIStroke", FloatBtn)
FloatStroke.Color = Theme.Accent
FloatStroke.Thickness = 1.5

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Name = "MainWindow"
MainFrame.Size = UDim2.new(0, 585, 0, 365)
MainFrame.Position = UDim2.new(0.5, -292, 0.5, -182)
MainFrame.BackgroundColor3 = Theme.BgMain
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Visible = false
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 10)
local MainStroke = Instance.new("UIStroke", MainFrame)
MainStroke.Color = Theme.Border
MainStroke.Thickness = 1.2

local UIScale = Instance.new("UIScale", MainFrame)
local function UpdateScale()
    local vp = Camera.ViewportSize
    if vp.X < 620 or vp.Y < 400 then
        UIScale.Scale = math.min(vp.X / 610, vp.Y / 395)
    else
        UIScale.Scale = 1
    end
end
UpdateScale()
Camera:GetPropertyChangedSignal("ViewportSize"):Connect(UpdateScale)

local Topbar = Instance.new("Frame", MainFrame)
Topbar.Size = UDim2.new(1, 0, 0, 38)
Topbar.BackgroundColor3 = Theme.BgSidebar
Topbar.BorderSizePixel = 0

-- Retrato do rosto do personagem do jogador
local AvatarImg = Instance.new("ImageLabel", Topbar)
AvatarImg.Name = "PlayerFaceAvatar"
AvatarImg.Size = UDim2.new(0, 28, 0, 28)
AvatarImg.Position = UDim2.new(0, 10, 0.5, -14)
AvatarImg.BackgroundColor3 = Theme.BgCard
AvatarImg.BorderSizePixel = 0
AvatarImg.Image = ""
Instance.new("UICorner", AvatarImg).CornerRadius = UDim.new(1, 0)
local AvatarStroke = Instance.new("UIStroke", AvatarImg)
AvatarStroke.Color = Theme.Accent
AvatarStroke.Thickness = 1.4

task.spawn(function()
    local ok, content = pcall(function()
        return Players:GetUserThumbnailAsync(LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size150x150)
    end)
    if ok and content and AvatarImg then
        AvatarImg.Image = content
    end
end)

local TopTitle = Instance.new("TextLabel", Topbar)
TopTitle.Size = UDim2.new(1, -120, 1, 0)
TopTitle.Position = UDim2.new(0, 44, 0, 0)
TopTitle.BackgroundTransparency = 1
TopTitle.Font = Enum.Font.GothamBold
TopTitle.Text = "🔥 DARKX HUB  |  <font color='#DC192D'>BLOX FRUITS</font>"
TopTitle.RichText = true
TopTitle.TextColor3 = Theme.TextPrimary
TopTitle.TextSize = 12
TopTitle.TextXAlignment = Enum.TextXAlignment.Left

local MinBtn = Instance.new("TextButton", Topbar)
MinBtn.Size = UDim2.new(0, 30, 0, 38)
MinBtn.Position = UDim2.new(1, -64, 0, 0)
MinBtn.BackgroundTransparency = 1
MinBtn.Text = "—"
MinBtn.Font = Enum.Font.GothamBold
MinBtn.TextColor3 = Theme.TextSecondary
MinBtn.TextSize = 13

local CloseBtn = Instance.new("TextButton", Topbar)
CloseBtn.Size = UDim2.new(0, 34, 0, 38)
CloseBtn.Position = UDim2.new(1, -34, 0, 0)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "✕"
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextColor3 = Theme.Accent
CloseBtn.TextSize = 14

local function MakeDraggable(dragArea, target)
    local dragging, dragInput, dragStart, startPos
    dragArea.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = target.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    dragArea.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            target.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end
MakeDraggable(Topbar, MainFrame)
MakeDraggable(KeyFrame, KeyFrame)
MakeDraggable(FloatBtn, FloatBtn)

local ActiveKeyRole = nil

local function UnlockHub(role)
    ActiveKeyRole = role
    KeyFrame.Visible = false
    MainFrame.Visible = true
    FloatBtn.Visible = false
    Notify("DARKX HUB", "Acesso liberado.", false)
end

SubmitKeyBtn.MouseButton1Click:Connect(function()
    if IsUserRevoked(LocalPlayer) then
        Notify("Acesso Removido", "Esta conta foi removida do acesso.", true)
        return
    end
    local typed = string.lower(string.gsub(KeyInput.Text, "%s+", ""))
    if typed == string.lower(OWNER_KEY) then
        UnlockHub("OWNER")
    elseif typed == string.lower(USER_KEY) then
        UnlockHub("USER")
    else
        Notify("Key Inválida", "Tente novamente.", true)
    end
end)

KeyInput.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        SubmitKeyBtn.MouseButton1Click:Fire()
    end
end)

MinBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    FloatBtn.Visible = true
end)
FloatBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
    FloatBtn.Visible = false
end)
CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

local Sidebar = Instance.new("ScrollingFrame", MainFrame)
Sidebar.Size = UDim2.new(0, 145, 1, -38)
Sidebar.Position = UDim2.new(0, 0, 0, 38)
Sidebar.BackgroundColor3 = Theme.BgSidebar
Sidebar.BorderSizePixel = 0
Sidebar.ScrollBarThickness = 2
Sidebar.ScrollBarImageColor3 = Theme.Accent
Sidebar.CanvasSize = UDim2.new(0, 0, 0, 0)
Sidebar.AutomaticCanvasSize = Enum.AutomaticSize.Y

local SidePadding = Instance.new("UIPadding", Sidebar)
SidePadding.PaddingTop = UDim.new(0, 8)
SidePadding.PaddingLeft = UDim.new(0, 8)
SidePadding.PaddingRight = UDim.new(0, 8)

local SideLayout = Instance.new("UIListLayout", Sidebar)
SideLayout.Padding = UDim.new(0, 4)

local ContentArea = Instance.new("Frame", MainFrame)
ContentArea.Size = UDim2.new(1, -145, 1, -38)
ContentArea.Position = UDim2.new(0, 145, 0, 38)
ContentArea.BackgroundColor3 = Theme.BgMain
ContentArea.BorderSizePixel = 0

local PageTitle = Instance.new("TextLabel", ContentArea)
PageTitle.Size = UDim2.new(1, -30, 0, 36)
PageTitle.Position = UDim2.new(0, 16, 0, 6)
PageTitle.BackgroundTransparency = 1
PageTitle.Font = Enum.Font.GothamBold
PageTitle.Text = "PVP"
PageTitle.TextColor3 = Theme.TextPrimary
PageTitle.TextSize = 18
PageTitle.TextXAlignment = Enum.TextXAlignment.Left

local PagesFolder = Instance.new("Folder", ContentArea)

-- ==========================================
-- COMPONENTES DE UI
-- ==========================================
local Tabs = {}
local FirstTab = true

local function CreateTab(name, icon)
    local TabBtn = Instance.new("TextButton", Sidebar)
    TabBtn.Size = UDim2.new(1, 0, 0, 30)
    TabBtn.BackgroundColor3 = Theme.BgCard
    TabBtn.BackgroundTransparency = 1
    TabBtn.Text = ""
    TabBtn.AutoButtonColor = false
    Instance.new("UICorner", TabBtn).CornerRadius = UDim.new(0, 6)

    local Indicator = Instance.new("Frame", TabBtn)
    Indicator.Size = UDim2.new(0, 3, 0, 16)
    Indicator.Position = UDim2.new(0, 2, 0.5, -8)
    Indicator.BackgroundColor3 = Theme.Accent
    Indicator.BorderSizePixel = 0
    Indicator.Visible = false
    Instance.new("UICorner", Indicator).CornerRadius = UDim.new(1, 0)

    local Label = Instance.new("TextLabel", TabBtn)
    Label.Size = UDim2.new(1, -14, 1, 0)
    Label.Position = UDim2.new(0, 10, 0, 0)
    Label.BackgroundTransparency = 1
    Label.Font = Enum.Font.GothamMedium
    Label.Text = icon .. " " .. name
    Label.TextColor3 = Theme.TextSecondary
    Label.TextSize = 11
    Label.TextXAlignment = Enum.TextXAlignment.Left

    local Page = Instance.new("ScrollingFrame", PagesFolder)
    Page.Name = name
    Page.Size = UDim2.new(1, -16, 1, -46)
    Page.Position = UDim2.new(0, 12, 0, 42)
    Page.BackgroundTransparency = 1
    Page.BorderSizePixel = 0
    Page.ScrollBarThickness = 3
    Page.ScrollBarImageColor3 = Theme.Accent
    Page.CanvasSize = UDim2.new(0, 0, 0, 0)
    Page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    Page.Visible = false

    local PagePad = Instance.new("UIPadding", Page)
    PagePad.PaddingRight = UDim.new(0, 6)
    PagePad.PaddingBottom = UDim.new(0, 10)

    local PageLayout = Instance.new("UIListLayout", Page)
    PageLayout.Padding = UDim.new(0, 6)

    local function Select()
        for _, t in pairs(Tabs) do
            t.Page.Visible = false
            t.Indicator.Visible = false
            TweenService:Create(t.Btn, TweenInfo.new(0.2), {BackgroundTransparency = 1}):Play()
            t.Label.TextColor3 = Theme.TextSecondary
        end
        Page.Visible = true
        Indicator.Visible = true
        TweenService:Create(TabBtn, TweenInfo.new(0.2), {BackgroundTransparency = 0}):Play()
        Label.TextColor3 = Theme.TextPrimary
        PageTitle.Text = name
    end

    TabBtn.MouseButton1Click:Connect(Select)
    table.insert(Tabs, {Btn = TabBtn, Indicator = Indicator, Label = Label, Page = Page})

    if FirstTab then
        FirstTab = false
        Select()
    end

    return Page
end

local function AddSection(page, title)
    local Sec = Instance.new("TextLabel", page)
    Sec.Size = UDim2.new(1, 0, 0, 22)
    Sec.BackgroundTransparency = 1
    Sec.Font = Enum.Font.GothamBold
    Sec.Text = "  " .. string.upper(title)
    Sec.TextColor3 = Theme.Accent
    Sec.TextSize = 10
    Sec.TextXAlignmen
    
