local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local VERSION = "1.9.2"
if not LocalPlayer then return end

local function getGuiParent()
    if typeof(gethui) == "function" then
        local ok, result = pcall(gethui)
        if ok and result then return result end
    end
    local ok, result = pcall(function() return LocalPlayer:WaitForChild("PlayerGui", 10) end)
    if ok then return result end
end
local GuiParent = getGuiParent()
if not GuiParent then return end
local old = GuiParent:FindFirstChild("TropicHUB")
if old then old:Destroy() end

local State = {Float=false, InfiniteJump=false, WalkOnAir=false, RunSpeed=false, Watching=nil, ShowInfo=false, AllFriendLines=false, SelectedFriendTarget=nil, AutoTeleport=false}
local AutoTeleportCount = 5 
local AutoTeleportPosition = "SAFE MODE" 
local AutoTeleportUnlimited = false
local AutoTeleportInitialCFrame = nil
local AutoTeleportSafeCFrame = nil
local AutoTeleportMode = "Teleport" 
local AutoTeleportTween = nil
local AutoTeleportToken = 0
local AutoTeleportStartCFrame = nil
local FloatSpeed = 4 
local RunSpeedValue = 16 
local OriginalWalkSpeed = nil
local Connections = {}
local FloatVelocity, FloatAttachment, AirPlatform
local Humanoid, RootPart
local InfoObjects = {}
local FriendLineObjects = {}
local FriendStatusCache = {}
local FriendLineCharacterConnections = {}
local OriginalCameraSubject

local function connect(name, connection)
    if Connections[name] then pcall(function() Connections[name]:Disconnect() end) end
    Connections[name] = connection
    return connection
end
local function disconnect(name)
    local c = Connections[name]
    if c then pcall(function() c:Disconnect() end); Connections[name] = nil end
end
local function parts(character)
    character = character or LocalPlayer.Character
    if not character then return nil,nil end
    return character:FindFirstChildOfClass("Humanoid"), character:FindFirstChild("HumanoidRootPart")
end

local function getFrontFacingCFrame(targetRoot, distance)
    distance = distance or 3.5
    local position = targetRoot.Position + targetRoot.CFrame.LookVector * distance
    return CFrame.lookAt(position, targetRoot.Position)
end

local function bindCharacter(character)
    Humanoid, RootPart = parts(character)
    if not Humanoid then Humanoid = character:WaitForChild("Humanoid", 8) end
    if not RootPart then RootPart = character:WaitForChild("HumanoidRootPart", 8) end
end
if LocalPlayer.Character then bindCharacter(LocalPlayer.Character) end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "TropicHUB"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.DisplayOrder = 999
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = GuiParent

local function enforceUppercaseText(obj)
    if obj:IsA("TextLabel") or obj:IsA("TextButton") then
        if not obj:GetAttribute("UppercaseHooked") then
            obj:SetAttribute("UppercaseHooked",true)
            obj:GetPropertyChangedSignal("Text"):Connect(function()
                local value=obj.Text
                local upper=string.upper(value)
                if value~=upper then obj.Text=upper end
            end)
            obj.Text=string.upper(obj.Text)
        end
    end
end
for _,obj in ipairs(ScreenGui:GetDescendants()) do enforceUppercaseText(obj) end
ScreenGui.DescendantAdded:Connect(enforceUppercaseText)

local ToastHolder=Instance.new("Frame")
ToastHolder.Name="ToastHolder"
ToastHolder.AnchorPoint=Vector2.new(0.5,0)
ToastHolder.Position=UDim2.new(0.5,0,0,10)
ToastHolder.Size=UDim2.fromOffset(220,38)
ToastHolder.BackgroundTransparency=1
ToastHolder.ZIndex=500
ToastHolder.Parent=ScreenGui

local ToastSerial=0
local ActiveToast=nil

local function popupNotification(message)
    if message==nil or tostring(message)=="" then return end

    ToastSerial+=1
    local thisToast=ToastSerial

    if ActiveToast and ActiveToast.Parent then
        ActiveToast:Destroy()
    end
    ActiveToast=nil

    local toast=Instance.new("TextLabel")
    toast.Name="ActiveNotification"
    toast.AnchorPoint=Vector2.new(0.5,0)
    toast.Position=UDim2.new(0.5,0,0,0)
    toast.Size=UDim2.new(1,0,0,34)
    toast.BackgroundColor3=Color3.fromRGB(15,29,46)
    toast.BackgroundTransparency=0.12
    toast.BorderSizePixel=0
    toast.Text=string.upper(tostring(message))
    toast.TextColor3=Color3.fromRGB(245,250,255)
    toast.Font=Enum.Font.GothamMedium
    toast.TextSize=10
    toast.TextWrapped=false
    toast.TextTransparency=0
    toast.TextXAlignment=Enum.TextXAlignment.Center
    toast.TextYAlignment=Enum.TextYAlignment.Center
    toast.TextTruncate=Enum.TextTruncate.AtEnd
    toast.ZIndex=501
    toast.Parent=ToastHolder

    local pad=Instance.new("UIPadding")
    pad.PaddingLeft=UDim.new(0,10)
    pad.PaddingRight=UDim.new(0,10)
    pad.Parent=toast

    local cr=Instance.new("UICorner")
    cr.CornerRadius=UDim.new(0,7)
    cr.Parent=toast

    local st=Instance.new("UIStroke")
    st.Color=Color3.fromRGB(100,145,180)
    st.Thickness=0.5
    st.Transparency=0.78
    st.Parent=toast

    ActiveToast=toast

    task.delay(2.4,function()
        if thisToast~=ToastSerial or not toast.Parent then return end
        local tw=TweenService:Create(toast,TweenInfo.new(0.2),{
            BackgroundTransparency=1,
            TextTransparency=1
        })
        tw:Play()
        tw.Completed:Wait()
        if thisToast==ToastSerial and ActiveToast==toast then
            ActiveToast=nil
            toast:Destroy()
        end
    end)
end

local function corner(obj, radius)
    local c=Instance.new("UICorner"); c.CornerRadius=UDim.new(0,radius or 8); c.Parent=obj
end
local function stroke(obj)
    local s=Instance.new("UIStroke"); s.Color=Color3.fromRGB(67,83,108); s.Thickness=1; s.Transparency=.12; s.Parent=obj
end
local function button(parent, text, size, pos, color, textSize)
    local b=Instance.new("TextButton")
    local baseColor=color or Color3.fromRGB(55,70,91)
    b:SetAttribute("BaseColor", baseColor)
    b.Size=size; b.Position=pos; b.BackgroundColor3=baseColor
    b.BorderSizePixel=0; b.AutoButtonColor=false; b.Text=text
    b.TextColor3=Color3.fromRGB(248,250,255); b.Font=Enum.Font.GothamBold
    b.TextSize=textSize or 11; b.Parent=parent; corner(b,7)
    local outline=Instance.new("UIStroke")
    outline.Color=Color3.fromRGB(105,126,153); outline.Thickness=1; outline.Transparency=0.48; outline.Parent=b
    b.MouseEnter:Connect(function()
        local current=b.BackgroundColor3
        b.BackgroundColor3=current:Lerp(Color3.fromRGB(255,255,255),0.09)
        outline.Transparency=0.12
    end)
    b.MouseLeave:Connect(function()
        b.BackgroundColor3=b:GetAttribute("BaseColor") or baseColor
        outline.Transparency=0.48
    end)
    return b
end
local function label(parent, text, size, pos, textSize, color)
    local l=Instance.new("TextLabel")
    l.Size=size; l.Position=pos; l.BackgroundTransparency=1; l.Text=text
    l.TextColor3=color or Color3.fromRGB(238,242,250); l.Font=Enum.Font.Gotham
    l.TextSize=textSize or 11; l.TextXAlignment=Enum.TextXAlignment.Left
    l.TextYAlignment=Enum.TextYAlignment.Center; l.Parent=parent; return l
end
local function draggable(obj, handle)
    local dragging, startInput, startPos = false, nil, nil
    handle = handle or obj
    handle.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then
            dragging=true; startInput=input.Position; startPos=obj.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseMovement) then
            local d=input.Position-startInput
            obj.Position=UDim2.new(startPos.X.Scale,startPos.X.Offset+d.X,startPos.Y.Scale,startPos.Y.Offset+d.Y)
        end
    end)
    handle.InputEnded:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then dragging=false end
    end)
end

local Main=Instance.new("Frame")
Main.Name="Main"; Main.Size=UDim2.fromOffset(300,320); Main.Position=UDim2.new(.5,-150,.24,0)
Main.BackgroundColor3=Color3.fromRGB(2,62,138); Main.BorderSizePixel=0; Main.ClipsDescendants=true; Main.Parent=ScreenGui
corner(Main,12); stroke(Main)
local MainGradient=Instance.new("UIGradient")
MainGradient.Color=ColorSequence.new({
    ColorSequenceKeypoint.new(0,Color3.fromRGB(72,202,228)),
    ColorSequenceKeypoint.new(0.48,Color3.fromRGB(33,158,188)),
    ColorSequenceKeypoint.new(1,Color3.fromRGB(0,119,182))
})
MainGradient.Rotation=0
MainGradient.Parent=Main

local Watermark=Instance.new("TextLabel")
Watermark.Name="TH_Watermark"; Watermark.BackgroundTransparency=1
Watermark.Size=UDim2.new(1,0,0,150); Watermark.Position=UDim2.new(0,0,.34,0)
Watermark.Text="TH"; Watermark.Font=Enum.Font.GothamBlack; Watermark.TextSize=116
Watermark.TextColor3=Color3.fromRGB(225,245,255); Watermark.TextTransparency=.70
Watermark.TextStrokeTransparency=.82; Watermark.TextStrokeColor3=Color3.fromRGB(0,45,95)
Watermark.ZIndex=1; Watermark.Parent=Main

local Header=Instance.new("Frame"); Header.Size=UDim2.new(1,0,0,34); Header.BackgroundColor3=Color3.fromRGB(2,62,138); Header.BorderSizePixel=0; Header.Parent=Main; corner(Header,12)
local cover=Instance.new("Frame"); cover.Size=UDim2.new(1,0,0,10); cover.Position=UDim2.new(0,0,1,-10); cover.BackgroundColor3=Header.BackgroundColor3; cover.BorderSizePixel=0; cover.Parent=Header
local LogoMark=Instance.new("TextLabel")
LogoMark.Name="TropicHUBLogo"; LogoMark.Size=UDim2.fromOffset(25,25); LogoMark.Position=UDim2.fromOffset(7,4)
LogoMark.BackgroundColor3=Color3.fromRGB(0,119,182); LogoMark.BorderSizePixel=0; LogoMark.Text="TH"
LogoMark.TextSize=13; LogoMark.Font=Enum.Font.GothamBlack; LogoMark.TextColor3=Color3.fromRGB(255,255,255); LogoMark.Parent=Header; corner(LogoMark,7)
local LogoStroke=Instance.new("UIStroke"); LogoStroke.Color=Color3.fromRGB(72,202,228); LogoStroke.Thickness=1; LogoStroke.Transparency=.15; LogoStroke.Parent=LogoMark
label(Header,"TropicHUB  |  v"..VERSION,UDim2.new(1,-82,1,0),UDim2.fromOffset(38,0),11,Color3.fromRGB(245,248,255)).Font=Enum.Font.GothamBold
local Min=button(Header,"−",UDim2.fromOffset(25,24),UDim2.new(1,-30,0,5),Color3.fromRGB(48,59,79),14)
local Controls=Instance.new("Frame"); Controls.Position=UDim2.fromOffset(8,42); Controls.Size=UDim2.new(1,-16,0,102); Controls.BackgroundColor3=Color3.fromRGB(34,45,63); Controls.BackgroundTransparency=0; Controls.BorderSizePixel=0; Controls.Parent=Main; corner(Controls,9)
local function control(text, x, w, color)
    return button(Controls,text,UDim2.new(w, -4,0,30),UDim2.new(x,2,0,0),color,10)
end
local FloatBtn=control("FLOAT: OFF",0,1/3)
local JumpBtn=control("INFINITE JUMP: OFF",1/3,1/3)
local AirBtn=control("WALK ON AIR: OFF",2/3,1/3)

local FloatSpeedText=label(Controls,"KECEPATAN FLOAT: 4",UDim2.new(1,0,0,15),UDim2.fromOffset(2,33),10,Color3.fromRGB(205,214,230))
local FloatTrack=Instance.new("Frame"); FloatTrack.Name="FloatSpeedTrack"; FloatTrack.Position=UDim2.new(0,2,0,52); FloatTrack.Size=UDim2.new(1,-4,0,7); FloatTrack.BackgroundColor3=Color3.fromRGB(66,78,99); FloatTrack.BorderSizePixel=0; FloatTrack.Active=true; FloatTrack.Parent=Controls; corner(FloatTrack,5)
local FloatFill=Instance.new("Frame"); FloatFill.Size=UDim2.new((FloatSpeed-1)/19,0,1,0); FloatFill.BackgroundColor3=Color3.fromRGB(54,190,139); FloatFill.BorderSizePixel=0; FloatFill.Parent=FloatTrack; corner(FloatFill,5)
local FloatKnob=Instance.new("Frame"); FloatKnob.Size=UDim2.fromOffset(15,15); FloatKnob.AnchorPoint=Vector2.new(.5,.5); FloatKnob.Position=UDim2.new((FloatSpeed-1)/19,0,.5,0); FloatKnob.BackgroundColor3=Color3.fromRGB(245,248,255); FloatKnob.BorderSizePixel=0; FloatKnob.Active=true; FloatKnob.Parent=FloatTrack; corner(FloatKnob,8); stroke(FloatKnob)
local function setFloatSpeedFromX(x)
    local width=math.max(FloatTrack.AbsoluteSize.X,1)
    local alpha=math.clamp((x-FloatTrack.AbsolutePosition.X)/width,0,1)
    FloatSpeed=math.floor(1+alpha*19+0.5)
    FloatSpeedText.Text="KECEPATAN FLOAT: "..FloatSpeed
    FloatFill.Size=UDim2.new((FloatSpeed-1)/19,0,1,0)
    FloatKnob.Position=UDim2.new((FloatSpeed-1)/19,0,.5,0)
    if State.Float and FloatVelocity then FloatVelocity.Velocity=Vector3.new(0,FloatSpeed,0) end
end
local draggingFloatSpeed=false
FloatTrack.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then
        draggingFloatSpeed=true; setFloatSpeedFromX(input.Position.X)
    end
end)
FloatKnob.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then
        draggingFloatSpeed=true; setFloatSpeedFromX(input.Position.X)
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if draggingFloatSpeed and (input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseMovement) then setFloatSpeedFromX(input.Position.X) end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then draggingFloatSpeed=false end
end)

local RunSpeedText=label(Controls,"RUN SPEED: 16",UDim2.new(1,0,0,15),UDim2.fromOffset(2,69),10,Color3.fromRGB(205,214,230))
local RunSpeedTrack=Instance.new("Frame"); RunSpeedTrack.Name="RunSpeedTrack"; RunSpeedTrack.Position=UDim2.new(0,2,0,88); RunSpeedTrack.Size=UDim2.new(1,-4,0,7); RunSpeedTrack.BackgroundColor3=Color3.fromRGB(66,78,99); RunSpeedTrack.BorderSizePixel=0; RunSpeedTrack.Active=true; RunSpeedTrack.Parent=Controls; corner(RunSpeedTrack,5)
local RunSpeedFill=Instance.new("Frame"); RunSpeedFill.Size=UDim2.new(0,0,1,0); RunSpeedFill.BackgroundColor3=Color3.fromRGB(91,153,255); RunSpeedFill.BorderSizePixel=0; RunSpeedFill.Parent=RunSpeedTrack; corner(RunSpeedFill,5)
local RunSpeedKnob=Instance.new("Frame"); RunSpeedKnob.Size=UDim2.fromOffset(15,15); RunSpeedKnob.AnchorPoint=Vector2.new(.5,.5); RunSpeedKnob.Position=UDim2.new(0,0,.5,0); RunSpeedKnob.BackgroundColor3=Color3.fromRGB(245,248,255); RunSpeedKnob.BorderSizePixel=0; RunSpeedKnob.Active=true; RunSpeedKnob.Parent=RunSpeedTrack; corner(RunSpeedKnob,8); stroke(RunSpeedKnob)
local function updateRunSpeedSlider()
    local alpha=(RunSpeedValue-16)/84
    RunSpeedText.Text="RUN SPEED: "..RunSpeedValue
    RunSpeedFill.Size=UDim2.new(alpha,0,1,0)
    RunSpeedKnob.Position=UDim2.new(alpha,0,.5,0)
end
local function setRunSpeedFromX(x)
    local width=math.max(RunSpeedTrack.AbsoluteSize.X,1)
    local alpha=math.clamp((x-RunSpeedTrack.AbsolutePosition.X)/width,0,1)
    RunSpeedValue=math.floor(16+alpha*84+0.5)
    updateRunSpeedSlider()
    if State.RunSpeed and Humanoid and Humanoid.Health>0 then Humanoid.WalkSpeed=RunSpeedValue end
end
local draggingRunSpeed=false
RunSpeedTrack.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then draggingRunSpeed=true; setRunSpeedFromX(input.Position.X) end
end)
RunSpeedKnob.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then draggingRunSpeed=true; setRunSpeedFromX(input.Position.X) end
end)
UserInputService.InputChanged:Connect(function(input)
    if draggingRunSpeed and (input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseMovement) then setRunSpeedFromX(input.Position.X) end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then draggingRunSpeed=false end
end)
updateRunSpeedSlider()

local AllLinesBtn=button(Main,"ALL FRIENDS: OFF",UDim2.new(1/3,-6,0,29),UDim2.new(0,8,0,181),Color3.fromRGB(65,72,88),9)
local ListBtn=button(Main,"≡  LIST PLAYER",UDim2.new(1/3,-6,0,29),UDim2.new(1/3,2,0,181),Color3.fromRGB(49,78,125),9)
local AutoTeleportBtn=button(Main,"↗  AUTO TP",UDim2.new(1/3,-6,0,29),UDim2.new(2/3,-4,0,181),Color3.fromRGB(57,72,96),9)
local Status=label(Main,"READY",UDim2.new(1,-16,0,17),UDim2.fromOffset(8,216),10,Color3.fromRGB(153,166,188))
Status.Visible=false
local lastStatusMessage=""
Status:GetPropertyChangedSignal("Text"):Connect(function()
    local message=tostring(Status.Text or "")
    if message~="" and message~=lastStatusMessage then
        lastStatusMessage=message
        popupNotification(message)
    end
end)
local RunSpeedBtn=button(Main,"RUN SPEED: OFF",UDim2.new(1,-16,0,27),UDim2.fromOffset(8,146),Color3.fromRGB(64,91,151),9)
local StopBtn=button(Main,"×  STOP ALL",UDim2.new(1,-16,0,29),UDim2.fromOffset(8,250),Color3.fromRGB(176,59,72),10)

local AutoArea=Instance.new("Frame"); AutoArea.Name="AutoTeleportArea"; AutoArea.Position=UDim2.fromOffset(8,207); AutoArea.Size=UDim2.new(1,-16,0,0); AutoArea.BackgroundColor3=Color3.fromRGB(34,46,64); AutoArea.BackgroundTransparency=0; AutoArea.BorderSizePixel=0; AutoArea.Visible=false; AutoArea.Parent=Main; corner(AutoArea,9)

local AutoTeleportCountBtn=button(AutoArea,"TARGET: 5",UDim2.new(.31,-3,0,28),UDim2.fromOffset(0,0),Color3.fromRGB(2,91,132),8)
local AutoTeleportModeBtn=button(AutoArea,"MOVE: TP",UDim2.new(.34,-3,0,28),UDim2.new(.31,3,0,0),Color3.fromRGB(2,91,132),8)
local AutoTeleportPositionBtn=button(AutoArea,"SAFE MODE",UDim2.new(.35,-3,0,28),UDim2.new(.65,3,0,0),Color3.fromRGB(2,91,132),8)
local AutoTeleportStartBtn=button(AutoArea,"START AUTO TP",UDim2.new(1,0,0,32),UDim2.fromOffset(0,34),Color3.fromRGB(0,150,76),10)
AutoTeleportStartBtn.TextColor3=Color3.fromRGB(255,255,255)
AutoTeleportStartBtn.TextTransparency=0
AutoTeleportStartBtn.BackgroundTransparency=0
AutoTeleportStartBtn.ZIndex=5
local StartGradient=Instance.new("UIGradient")
StartGradient.Color=ColorSequence.new(Color3.fromRGB(0,220,105),Color3.fromRGB(0,125,65))
StartGradient.Rotation=0
StartGradient.Parent=AutoTeleportStartBtn
local StartStroke=Instance.new("UIStroke")
StartStroke.Color=Color3.fromRGB(120,255,180); StartStroke.Thickness=1.4; StartStroke.Transparency=0.05; StartStroke.Parent=AutoTeleportStartBtn
local ActiveMenu = nil
local miscOpen = false
local PlayerArea, Footer, MiscPanel
local renderPlayers
local COLOR_ON = Color3.fromRGB(20,156,111)
local COLOR_OFF = Color3.fromRGB(57,72,96)
local COLOR_SELECTED = Color3.fromRGB(0,119,182)
local function setButtonColor(btn, color)
    if not btn then return end
    btn:SetAttribute("BaseColor", color)
    btn.BackgroundColor3 = color
end
local function updateMainLayout()
    local baseHeight, stopY
    if ActiveMenu == "Players" then
        PlayerArea.Visible=true; AutoArea.Visible=false
        PlayerArea.Position=UDim2.fromOffset(8,239); PlayerArea.Size=UDim2.new(1,-16,0,230)
        baseHeight=560; stopY=490
    elseif ActiveMenu == "Auto" then
        PlayerArea.Visible=false; AutoArea.Visible=true
        AutoArea.Position=UDim2.fromOffset(8,239); AutoArea.Size=UDim2.new(1,-16,0,68)
        baseHeight=386; stopY=316
    else
        PlayerArea.Visible=false; AutoArea.Visible=false
        PlayerArea.Size=UDim2.new(1,-16,0,0); AutoArea.Size=UDim2.new(1,-16,0,0)
        baseHeight=320; stopY=250
    end
    
    Main.Size=UDim2.fromOffset(300, baseHeight + (miscOpen and 120 or 0))
    StopBtn.Position=UDim2.fromOffset(8, stopY + (miscOpen and 0 or 0))
    Footer.Position=UDim2.new(0,8,1,-31)
    if miscOpen then
        MiscPanel.Position=UDim2.new(0,8,1,-143)
        MiscPanel.Visible=true
        
        StopBtn.Position=UDim2.fromOffset(8, baseHeight-70)
    else
        MiscPanel.Visible=false
        StopBtn.Position=UDim2.fromOffset(8, baseHeight-70)
    end
    setButtonColor(ListBtn, ActiveMenu=="Players" and COLOR_SELECTED or Color3.fromRGB(49,78,125))
    setButtonColor(AutoTeleportBtn, ActiveMenu=="Auto" and COLOR_SELECTED or Color3.fromRGB(57,72,96))
    ListBtn.Text="≡  LIST PLAYER"
    AutoTeleportBtn.Text="↗  AUTO TP"
    if ActiveMenu == "Players" then renderPlayers() end
end

PlayerArea=Instance.new("Frame"); PlayerArea.Name="PlayerArea"; PlayerArea.Position=UDim2.fromOffset(8,239); PlayerArea.Size=UDim2.new(1,-16,0,0); PlayerArea.BackgroundColor3=Color3.fromRGB(34,46,64); PlayerArea.BackgroundTransparency=0; PlayerArea.BorderSizePixel=0; PlayerArea.Visible=false; PlayerArea.Parent=Main; corner(PlayerArea,9)

local Search=Instance.new("TextBox"); Search.Name="SearchPlayers"; Search.Size=UDim2.new(1,-132,0,30); Search.Position=UDim2.fromOffset(0,0); Search.BackgroundColor3=Color3.fromRGB(35,43,59); Search.BorderSizePixel=0; Search.PlaceholderText="SEARCH NAME / USERNAME..."; Search.PlaceholderColor3=Color3.fromRGB(155,166,185); Search.Text=""; Search.ClearTextOnFocus=false; Search.TextColor3=Color3.fromRGB(245,248,255); Search.Font=Enum.Font.Gotham; Search.TextSize=11; Search.Parent=PlayerArea; corner(Search,7)
local RefreshBtn=button(PlayerArea,"REFRESH",UDim2.new(0,48,0,30),UDim2.new(1,-128,0,0),Color3.fromRGB(55,94,132),8)
local InfoBtn=button(PlayerArea,"SHOW INFO: OFF",UDim2.new(0,76,0,30),UDim2.new(1,-76,0,0),Color3.fromRGB(91,76,135),8)
local PlayerScroll=Instance.new("ScrollingFrame"); PlayerScroll.Name="PlayerScroll"; PlayerScroll.Position=UDim2.fromOffset(0,68); PlayerScroll.Size=UDim2.new(1,0,0,138); PlayerScroll.BackgroundColor3=Color3.fromRGB(24,32,47); PlayerScroll.BorderSizePixel=0; PlayerScroll.ScrollBarThickness=4; PlayerScroll.CanvasSize=UDim2.new(0,0,0,0); PlayerScroll.AutomaticCanvasSize=Enum.AutomaticSize.Y; PlayerScroll.Parent=PlayerArea; corner(PlayerScroll,7)

local PlayerLayout=Instance.new("UIListLayout"); PlayerLayout.Padding=UDim.new(0,4); PlayerLayout.SortOrder=Enum.SortOrder.LayoutOrder; PlayerLayout.Parent=PlayerScroll
local pad=Instance.new("UIPadding"); pad.PaddingTop=UDim.new(0,4); pad.PaddingBottom=UDim.new(0,4); pad.PaddingLeft=UDim.new(0,4); pad.PaddingRight=UDim.new(0,4); pad.Parent=PlayerScroll

local function setState(btn, name, enabled)
    btn.Text=name..(enabled and ": ON" or ": OFF")
    setButtonColor(btn, enabled and COLOR_ON or COLOR_OFF)
end
local function stopFloat()
    State.Float=false; disconnect("FloatLoop")
    if FloatVelocity then pcall(function() FloatVelocity:Destroy() end) end
    if FloatAttachment then pcall(function() FloatAttachment:Destroy() end) end
    FloatVelocity,FloatAttachment=nil,nil; setState(FloatBtn,"FLOAT",false)
end
local function stopRunSpeed()
    State.RunSpeed=false
    if Humanoid and Humanoid.Parent and Humanoid.Health>0 and OriginalWalkSpeed then
        pcall(function() Humanoid.WalkSpeed=OriginalWalkSpeed end)
    end
    OriginalWalkSpeed=nil
    setState(RunSpeedBtn,"RUN SPEED",false)
end
local function startRunSpeed()
    if not Humanoid or not Humanoid.Parent or Humanoid.Health<=0 then Status.Text="CHARACTER IS NOT READY"; return end
    if not State.RunSpeed then OriginalWalkSpeed=Humanoid.WalkSpeed end
    State.RunSpeed=true
    Humanoid.WalkSpeed=RunSpeedValue
    setState(RunSpeedBtn,"RUN SPEED",true)
    Status.Text="RUN SPEED ENABLED: "..RunSpeedValue
end
local function stopAir()
    State.WalkOnAir=false; disconnect("AirLoop")
    if AirPlatform then pcall(function() AirPlatform:Destroy() end) end
    AirPlatform=nil; setState(AirBtn,"WALK ON AIR",false)
end
local function stopJump()
    State.InfiniteJump=false; disconnect("JumpLoop"); setState(JumpBtn,"INFINITE JUMP",false)
end
local function stopWatch()
    State.Watching=nil
    local cam=workspace.CurrentCamera
    local hum=LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    if cam and hum then cam.CameraType=Enum.CameraType.Custom; cam.CameraSubject=hum end
end
local function clearInfo()
    for plr, obj in pairs(InfoObjects) do
        if obj then pcall(function() obj:Destroy() end) end
        InfoObjects[plr]=nil
    end
end

local FriendListCache = {}
local FRIEND_CACHE_SECONDS = 300

local function getFriendSet(player, forceRefresh)
    if not player or player.Parent ~= Players then return nil end

    local cached = FriendListCache[player.UserId]
    if not forceRefresh and cached and (os.clock() - cached.Time) < FRIEND_CACHE_SECONDS then
        return cached.Ids
    end

    local ok, pages = pcall(function()
        return Players:GetFriendsAsync(player.UserId)
    end)
    if not ok or not pages then
        return nil
    end

    local ids = {}
    local pageCount = 0
    while pages and pageCount < 100 do
        pageCount += 1

        local pageOk, currentPage = pcall(function()
            return pages:GetCurrentPage()
        end)
        if not pageOk or type(currentPage) ~= "table" then
            return nil
        end

        for _, friendInfo in ipairs(currentPage) do
            local userId = friendInfo.Id or friendInfo.id or friendInfo.UserId
            if type(userId) == "number" then
                ids[userId] = true
            end
        end

        local finishedOk, finished = pcall(function()
            return pages.IsFinished
        end)
        if not finishedOk or finished then
            break
        end

        local advanceOk = pcall(function()
            pages:AdvanceToNextPageAsync()
        end)
        if not advanceOk then
            return nil
        end
    end

    FriendListCache[player.UserId] = {
        Time = os.clock(),
        Ids = ids
    }
    return ids
end

local function countServerFriends(target, friendSet)
    if not target or not friendSet then return nil end
    local total = 0
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= target and friendSet[plr.UserId] then
            total += 1
        end
    end
    return total
end

local function refreshServerFriendCounts()
    for target, obj in pairs(InfoObjects) do
        if obj and obj.UpdateServerCount then
            task.defer(obj.UpdateServerCount)
        end
    end
end

local function stopInfo()
    State.ShowInfo=false; clearInfo(); InfoBtn.Text="SHOW INFO: OFF"; InfoBtn.BackgroundColor3=Color3.fromRGB(91,76,135)
end

local function friendPairKey(a, b)
    local idA, idB = a.UserId, b.UserId
    if idA > idB then idA, idB = idB, idA end
    return tostring(idA)..":"..tostring(idB)
end

local FriendLineRequestId = 0
local PreviousSelectedTargetUserId = nil

local FriendLineRespawnConnections = {}
local FriendPairRegistry = {} 

local function removeFriendLine(key)
    local entry = FriendLineObjects[key]
    if not entry then return end
    if entry.Beam then pcall(function() entry.Beam:Destroy() end) end
    if entry.AttachmentA then pcall(function() entry.AttachmentA:Destroy() end) end
    if entry.AttachmentB then pcall(function() entry.AttachmentB:Destroy() end) end
    FriendLineObjects[key] = nil
end

local function clearFriendLineRespawnConnections()
    for _, connections in pairs(FriendLineRespawnConnections) do
        if type(connections) == "table" then
            for _, connection in pairs(connections) do
                if connection then pcall(function() connection:Disconnect() end) end
            end
        elseif connections then
            pcall(function() connections:Disconnect() end)
        end
    end
    table.clear(FriendLineRespawnConnections)
end

local function clearFriendLines()
    for key in pairs(FriendLineObjects) do
        removeFriendLine(key)
    end
    table.clear(FriendPairRegistry)
    clearFriendLineRespawnConnections()
end

local function addFriendLine(a, b)
    if not a or not b or a == b then return false end
    local key = friendPairKey(a, b)
    local existing = FriendLineObjects[key]

    if existing then
        local valid = existing.Beam and existing.Beam.Parent
            and existing.AttachmentA and existing.AttachmentA.Parent
            and existing.AttachmentB and existing.AttachmentB.Parent
        if valid then return true end
        removeFriendLine(key)
    end

    local charA, charB = a.Character, b.Character
    if not charA or not charB then return false end

    local rootA = charA:FindFirstChild("HumanoidRootPart")
        or charA:WaitForChild("HumanoidRootPart", 10)
    local rootB = charB:FindFirstChild("HumanoidRootPart")
        or charB:WaitForChild("HumanoidRootPart", 10)
    if not rootA or not rootB or a.Character ~= charA or b.Character ~= charB then
        return false
    end

    local attA = Instance.new("Attachment")
    attA.Name = "MT_FriendLineA"
    attA.Parent = rootA

    local attB = Instance.new("Attachment")
    attB.Name = "MT_FriendLineB"
    attB.Parent = rootB

    local beam = Instance.new("Beam")
    beam.Name = "MT_FriendConnection"
    beam.Attachment0 = attA
    beam.Attachment1 = attB
    beam.FaceCamera = true
    beam.Width0 = 0.20
    beam.Width1 = 0.20
    beam.Color = ColorSequence.new(Color3.fromRGB(255, 40, 40))
    beam.LightEmission = 0.75
    beam.Transparency = NumberSequence.new(0.03)
    beam.Parent = workspace

    FriendLineObjects[key] = {
        Beam = beam,
        AttachmentA = attA,
        AttachmentB = attB,
        UserIdA = a.UserId,
        UserIdB = b.UserId
    }
    return true
end

local function getPlayerByUserId(userId)
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr.UserId == userId then return plr end
    end
    return nil
end

local function rebuildLinesForPlayer(plr)
    if not plr or plr.Parent ~= Players then return end
    task.spawn(function()
        
        local character = plr.Character
        if not character then return end
        character:WaitForChild("HumanoidRootPart", 10)
        if plr.Character ~= character or plr.Parent ~= Players then return end

        for key, pair in pairs(FriendPairRegistry) do
            if pair.UserIdA == plr.UserId or pair.UserIdB == plr.UserId then
                local a = getPlayerByUserId(pair.UserIdA)
                local b = getPlayerByUserId(pair.UserIdB)
                if a and b then
                    addFriendLine(a, b)
                end
            end
        end
    end)
end

local function watchFriendCharacter(plr)
    if FriendLineRespawnConnections[plr] then return end

    local connections = {}
    connections.Added = plr.CharacterAdded:Connect(function(character)
        task.delay(0.75, function()
            if (State.AllFriendLines or State.SelectedFriendTarget) and plr.Parent == Players
                and plr.Character == character then
                rebuildLinesForPlayer(plr)
            end
        end)
    end)
    connections.Removing = plr.CharacterRemoving:Connect(function()

        for key, pair in pairs(FriendPairRegistry) do
            if pair.UserIdA == plr.UserId or pair.UserIdB == plr.UserId then
                removeFriendLine(key)
            end
        end
    end)
    FriendLineRespawnConnections[plr] = connections
end

local function unwatchFriendCharacter(plr)
    local connections = FriendLineRespawnConnections[plr]
    if not connections then return end
    for _, connection in pairs(connections) do
        if connection then pcall(function() connection:Disconnect() end) end
    end
    FriendLineRespawnConnections[plr] = nil
end

local function refreshFriendLines(forceRefresh)
    FriendLineRequestId += 1
    local requestId = FriendLineRequestId

    if not State.AllFriendLines and not State.SelectedFriendTarget then
        clearFriendLines()
        return
    end

    local playerList = Players:GetPlayers()
    for _, plr in ipairs(playerList) do
        watchFriendCharacter(plr)
    end

    task.spawn(function()
        local friendSets = {}
        local failedAll = 0
        local target = State.SelectedFriendTarget
        local selectedFetchFailed = false

        if State.AllFriendLines then
            for _, plr in ipairs(playerList) do
                if requestId ~= FriendLineRequestId then return end

                local wasCached = FriendListCache[plr.UserId]
                    and not forceRefresh
                    and (os.clock() - FriendListCache[plr.UserId].Time) < FRIEND_CACHE_SECONDS

                local ids = getFriendSet(plr, forceRefresh == true)
                friendSets[plr] = ids
                if not ids then
                    failedAll += 1
                elseif not wasCached then

                    task.wait(0.35)
                end
            end
        end

        if requestId ~= FriendLineRequestId then return end

        target = State.SelectedFriendTarget
        if target and target.Parent == Players then
            local ids = friendSets[target]
            if not ids then
                local cached = FriendListCache[target.UserId]
                    and not forceRefresh
                    and (os.clock() - FriendListCache[target.UserId].Time) < FRIEND_CACHE_SECONDS
                ids = getFriendSet(target, forceRefresh == true)
                if not ids then
                    selectedFetchFailed = true
                elseif not cached and not State.AllFriendLines then
                    task.wait(0.35)
                end
            end
            friendSets[target] = ids
        end

        if requestId ~= FriendLineRequestId then return end

        local desiredAll = {}
        local desiredSelected = {}

        local function markPair(destination, a, b)
            if not a or not b or a == b then return end
            local key = friendPairKey(a, b)
            destination[key] = {
                UserIdA = math.min(a.UserId, b.UserId),
                UserIdB = math.max(a.UserId, b.UserId)
            }
        end

        if State.AllFriendLines then
            for i = 1, #playerList do
                local a = playerList[i]
                local friendsA = friendSets[a]
                for j = i + 1, #playerList do
                    local b = playerList[j]
                    local friendsB = friendSets[b]
                    local connected =
                        (friendsA and friendsA[b.UserId] == true)
                        or (friendsB and friendsB[a.UserId] == true)
                    if connected then markPair(desiredAll, a, b) end
                end
            end
        end

        target = State.SelectedFriendTarget
        local serverFriendCount = 0
        local targetFriends = target and friendSets[target]
        if target and target.Parent == Players and targetFriends then
            for _, plr in ipairs(playerList) do
                if plr ~= target and targetFriends[plr.UserId] then
                    serverFriendCount += 1
                    markPair(desiredSelected, target, plr)
                end
            end
        end

        if requestId ~= FriendLineRequestId then return end

        if not State.AllFriendLines then
            for _, pair in pairs(FriendPairRegistry) do
                pair.AllMode = nil
            end
        elseif failedAll == 0 then
            for key, pair in pairs(FriendPairRegistry) do
                pair.AllMode = desiredAll[key] and true or nil
            end
            for key, pair in pairs(desiredAll) do
                local entry = FriendPairRegistry[key] or {
                    UserIdA = pair.UserIdA,
                    UserIdB = pair.UserIdB
                }
                entry.AllMode = true
                FriendPairRegistry[key] = entry
            end
        else
            for key, pair in pairs(desiredAll) do
                local entry = FriendPairRegistry[key] or {
                    UserIdA = pair.UserIdA,
                    UserIdB = pair.UserIdB
                }
                entry.AllMode = true
                FriendPairRegistry[key] = entry
            end
        end

        local currentTargetUserId = target and target.Parent == Players and target.UserId or nil
        if PreviousSelectedTargetUserId and PreviousSelectedTargetUserId ~= currentTargetUserId then
            for _, pair in pairs(FriendPairRegistry) do
                if pair.UserIdA == PreviousSelectedTargetUserId or pair.UserIdB == PreviousSelectedTargetUserId then
                    pair.SelectedMode = nil
                end
            end
        end
        PreviousSelectedTargetUserId = currentTargetUserId

        if not target then
            for _, pair in pairs(FriendPairRegistry) do
                pair.SelectedMode = nil
            end
        elseif not selectedFetchFailed and targetFriends then
            for key, pair in pairs(FriendPairRegistry) do
                if pair.UserIdA == target.UserId or pair.UserIdB == target.UserId then
                    pair.SelectedMode = desiredSelected[key] and true or nil
                end
            end
            for key, pair in pairs(desiredSelected) do
                local entry = FriendPairRegistry[key] or {
                    UserIdA = pair.UserIdA,
                    UserIdB = pair.UserIdB
                }
                entry.SelectedMode = true
                FriendPairRegistry[key] = entry
            end
        end

        for key, pair in pairs(FriendPairRegistry) do
            if not pair.AllMode and not pair.SelectedMode then
                FriendPairRegistry[key] = nil
                removeFriendLine(key)
            end
        end

        local visibleCount = 0
        for key, pair in pairs(FriendPairRegistry) do
            local a = getPlayerByUserId(pair.UserIdA)
            local b = getPlayerByUserId(pair.UserIdB)
            if a and b then
                if addFriendLine(a, b) then visibleCount += 1 end
            else
                removeFriendLine(key)
            end
        end

        if requestId ~= FriendLineRequestId then return end

        if target and target.Parent == Players and State.SelectedFriendTarget == target then
            if selectedFetchFailed or not targetFriends then
                Status.Text = "FRIEND LIST FOR "..target.Name.." FAILED TO LOAD; PREVIOUS LINES WERE KEPT"
            elseif serverFriendCount == 0 then
                Status.Text = target.Name.." HAS NO OTHER FRIENDS IN THIS SERVER"
            else
                Status.Text = "FRIENDS OF "..target.Name.." IN SERVER: "..serverFriendCount
            end
        elseif State.AllFriendLines then
            Status.Text = "ALL FRIEND CONNECTION LINES ENABLED: "..visibleCount
        end

        if State.AllFriendLines and State.SelectedFriendTarget then
            Status.Text = "ALL FRIEND CONNECTIONS AND SELECTED PLAYER FRIENDS ARE DISPLAYED"
        end
        if failedAll > 0 then
            Status.Text = Status.Text.." | "..failedAll.." LISTS FAILED; PREVIOUS CONNECTIONS WERE KEPT"
        end

        task.defer(renderPlayers)
    end)
end

local function toggleAllFriendLines()
    State.AllFriendLines = not State.AllFriendLines
    AllLinesBtn.Text = State.AllFriendLines and "F  ALL FRIENDS: ON" or "F  ALL FRIENDS: OFF"
    setButtonColor(AllLinesBtn, State.AllFriendLines and COLOR_ON or Color3.fromRGB(65,72,88))

    if State.AllFriendLines then
        Status.Text = "LOADING ALL FRIEND CONNECTIONS..."
    else
        Status.Text = "ALL FRIEND CONNECTION LINES DISABLED"
    end
    refreshFriendLines(false)
    task.defer(renderPlayers)
end

local function toggleSelectedFriendLines(target)
    if State.SelectedFriendTarget == target then
        State.SelectedFriendTarget = nil
        Status.Text = "SELECTED PLAYER FRIEND LINES DISABLED"
    else
        State.SelectedFriendTarget = target
        Status.Text = "CHECKING FRIENDS IN "..target.Name.."..."
    end
    refreshFriendLines(false)
    task.defer(renderPlayers)
end

local function updateAutoTeleportButtons()
    AutoTeleportBtn.Text = State.AutoTeleport and "↗  AUTO TP" or "↗  AUTO TP"
    AutoTeleportStartBtn.Text = State.AutoTeleport and "STOP AUTO TP" or "START AUTO TP"
    setButtonColor(AutoTeleportStartBtn, State.AutoTeleport and Color3.fromRGB(190,48,62) or COLOR_ON)
    AutoTeleportStartBtn.BackgroundColor3 = State.AutoTeleport
        and Color3.fromRGB(175,25,42) or Color3.fromRGB(0,150,76)
    AutoTeleportStartBtn.TextColor3=Color3.fromRGB(255,255,255)
    AutoTeleportStartBtn.TextTransparency=0
    AutoTeleportStartBtn.BackgroundTransparency=0
    if StartGradient then
        StartGradient.Color = State.AutoTeleport
            and ColorSequence.new(Color3.fromRGB(255,75,85),Color3.fromRGB(150,0,25))
            or ColorSequence.new(Color3.fromRGB(0,220,105),Color3.fromRGB(0,125,65))
    end
end

local function stopAutoTeleport(restorePosition)
    AutoTeleportToken += 1
    if AutoTeleportTween then pcall(function() AutoTeleportTween:Cancel() end); AutoTeleportTween=nil end
    -- Lepaskan pengunci ketinggian sebelum karakter dipulangkan.
    disconnect("SafeAltitudeLock")
    State.AutoTeleport = false
    local saved = AutoTeleportInitialCFrame
    AutoTeleportInitialCFrame = nil
    AutoTeleportSafeCFrame = nil
    if restorePosition and State.WalkOnAir then stopAir() end
    if restorePosition and saved then
        local own = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if own then
            pcall(function()
                own.AssemblyLinearVelocity = Vector3.zero
                own.AssemblyAngularVelocity = Vector3.zero
                own.CFrame = saved
            end)
        end
    end
    updateAutoTeleportButtons()
end

local function getAutoTeleportDestination(targetRoot, safeCFrame)
    if AutoTeleportPosition == "SAFE MODE" then
        return safeCFrame
    elseif AutoTeleportPosition == "BACK" then
        local p = targetRoot.Position - targetRoot.CFrame.LookVector * 3.5
        return CFrame.lookAt(p, targetRoot.Position)
    end
    return getFrontFacingCFrame(targetRoot, 3.5)
end

-- Ambil batas horizontal map dari permukaan fisik yang cukup besar.
-- Batas ini hanya dipakai untuk memilih koordinat X/Z acak; ketinggian Y tetap.
local function getSafeMapBounds()
    local minX, maxX, minZ, maxZ = math.huge, -math.huge, math.huge, -math.huge
    local found = false
    for _, item in ipairs(workspace:GetDescendants()) do
        if item:IsA("BasePart") and item.Anchored and item.CanCollide then
            local size = item.Size
            if size.X >= 3 and size.Z >= 3 and size.Y <= 100
                and size.X <= 2048 and size.Z <= 2048 then
                local belongsToPlayer = false
                local ancestor = item.Parent
                while ancestor and ancestor ~= workspace do
                    if ancestor:IsA("Model") and Players:GetPlayerFromCharacter(ancestor) then
                        belongsToPlayer = true
                        break
                    end
                    ancestor = ancestor.Parent
                end
                if not belongsToPlayer then
                    local halfX, halfZ = size.X * 0.5, size.Z * 0.5
                    minX = math.min(minX, item.Position.X - halfX)
                    maxX = math.max(maxX, item.Position.X + halfX)
                    minZ = math.min(minZ, item.Position.Z - halfZ)
                    maxZ = math.max(maxZ, item.Position.Z + halfZ)
                    found = true
                end
            end
        end
    end
    if not found or minX >= maxX or minZ >= maxZ then return nil end
    return minX, maxX, minZ, maxZ
end

local function startSafeMapTeleport(own)
    local minX, maxX, minZ, maxZ = getSafeMapBounds()
    if not minX then
        Status.Text = "SAFE MODE: MAP BOUNDS NOT FOUND"
        return false
    end

    -- Sisakan sedikit jarak dari batas terluar agar titik acak tidak tepat di tepi map.
    local inset = 5
    if maxX - minX > inset * 2 then minX, maxX = minX + inset, maxX - inset end
    if maxZ - minZ > inset * 2 then minZ, maxZ = minZ + inset, maxZ - inset end

    AutoTeleportInitialCFrame = own.CFrame
    local safeAltitude = own.Position.Y + 80
    AutoTeleportSafeCFrame = CFrame.new(own.Position.X, safeAltitude, own.Position.Z)
    AutoTeleportToken += 1
    local token = AutoTeleportToken
    State.AutoTeleport = true
    updateAutoTeleportButtons()
    Status.Text = "SAFE MODE: RISING TO +80 STUDS..."

    -- Teleport ke ketinggian aman dan pasang altitude lock tanpa jeda/yield.
    stopAir()
    local character = LocalPlayer.Character
    local currentRoot = character and character:FindFirstChild("HumanoidRootPart")
    local currentHum = character and character:FindFirstChildOfClass("Humanoid")
    if not currentRoot or not currentHum or currentHum.Health <= 0 then
        stopAutoTeleport(false)
        Status.Text = "SAFE MODE: CHARACTER IS NOT READY"
        return false
    end

    currentRoot.CFrame = AutoTeleportSafeCFrame
    local initialVelocity = currentRoot.AssemblyLinearVelocity
    currentRoot.AssemblyLinearVelocity = Vector3.new(initialVelocity.X, 0, initialVelocity.Z)
    currentRoot.AssemblyAngularVelocity = Vector3.zero

    connect("SafeAltitudeLock", RunService.PreSimulation:Connect(function()
        if token ~= AutoTeleportToken or not State.AutoTeleport then
            disconnect("SafeAltitudeLock")
            return
        end
        local activeCharacter = LocalPlayer.Character
        local root = activeCharacter and activeCharacter:FindFirstChild("HumanoidRootPart")
        local hum = activeCharacter and activeCharacter:FindFirstChildOfClass("Humanoid")
        if not root or not hum or hum.Health <= 0 then
            disconnect("SafeAltitudeLock")
            return
        end

        -- Kunci Y saja. X/Z bebas berubah mengikuti teleport acak horizontal.
        local currentCFrame = root.CFrame
        if math.abs(currentCFrame.Position.Y - safeAltitude) > 0.015 then
            root.CFrame = CFrame.new(currentCFrame.Position.X, safeAltitude, currentCFrame.Position.Z)
                * currentCFrame.Rotation
        end
        local velocity = root.AssemblyLinearVelocity
        if math.abs(velocity.Y) > 0.01 then
            root.AssemblyLinearVelocity = Vector3.new(velocity.X, 0, velocity.Z)
        end
    end))

    task.spawn(function()
        local rng = Random.new()
        local step = 0
        while token == AutoTeleportToken and State.AutoTeleport and ScreenGui.Parent do
            local activeCharacter = LocalPlayer.Character
            currentRoot = activeCharacter and activeCharacter:FindFirstChild("HumanoidRootPart")
            currentHum = activeCharacter and activeCharacter:FindFirstChildOfClass("Humanoid")
            if not currentRoot or not currentHum or currentHum.Health <= 0 then break end

            local x = rng:NextNumber(minX, maxX)
            local z = rng:NextNumber(minZ, maxZ)
            local rotation = currentRoot.CFrame.Rotation
            local destination = CFrame.new(x, safeAltitude, z) * rotation

            if AutoTeleportMode == "Slide" then
                -- Samakan gerakan SLIDE dengan FRONT/BACK: Tween horizontal 0,18 detik.
                local ok, tween = pcall(function()
                    return TweenService:Create(currentRoot,
                        TweenInfo.new(0.18, Enum.EasingStyle.Linear, Enum.EasingDirection.Out),
                        {CFrame = destination})
                end)
                if ok and tween then
                    AutoTeleportTween = tween
                    tween:Play()
                    tween.Completed:Wait()
                    if AutoTeleportTween == tween then AutoTeleportTween = nil end
                end
            else
                -- Samakan TP dengan FRONT/BACK: perpindahan instan + jeda 0,15 detik.
                pcall(function()
                    currentRoot.CFrame = destination
                    local velocity = currentRoot.AssemblyLinearVelocity
                    currentRoot.AssemblyLinearVelocity = Vector3.new(velocity.X, 0, velocity.Z)
                end)
                task.wait(0.15)
            end

            if token ~= AutoTeleportToken or not State.AutoTeleport then break end
            step += 1
            Status.Text = "SAFE MODE: RANDOM HORIZONTAL " .. string.upper(AutoTeleportMode) .. " " .. step .. " | HEIGHT +80"
            -- Jeda antar-destinasi sama dengan loop FRONT/BACK.
            task.wait(0.12)
        end

        if token == AutoTeleportToken then
            disconnect("SafeAltitudeLock")
            local saved = AutoTeleportInitialCFrame
            local finalRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if finalRoot and saved then
                pcall(function()
                    finalRoot.AssemblyLinearVelocity = Vector3.zero
                    finalRoot.AssemblyAngularVelocity = Vector3.zero
                    finalRoot.CFrame = saved
                end)
            end
            AutoTeleportInitialCFrame = nil
            AutoTeleportSafeCFrame = nil
            State.AutoTeleport = false
            updateAutoTeleportButtons()
            Status.Text = "SAFE MODE STOPPED; RETURNED TO START POSITION"
        end
    end)
    return true
end

local function startAutoTeleport()
    local own = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    if not own or not hum or hum.Health <= 0 then
        Status.Text = "CHARACTER IS NOT READY"
        return
    end

    -- Safe Mode memakai satu titik tetap di ketinggian +80 stud.
    if AutoTeleportPosition == "SAFE MODE" then
        startSafeMapTeleport(own)
        return
    end

    local candidates = {}
    for _, target in ipairs(Players:GetPlayers()) do
        if target ~= LocalPlayer then
            local character = target.Character
            local targetHum = character and character:FindFirstChildOfClass("Humanoid")
            local targetRoot = character and character:FindFirstChild("HumanoidRootPart")
            if targetHum and targetHum.Health > 0 and targetRoot then
                table.insert(candidates, target)
            end
        end
    end
    if #candidates == 0 then
        Status.Text = "NO OTHER PLAYERS ARE AVAILABLE"
        return
    end

    for i = #candidates, 2, -1 do
        local j = math.random(1, i)
        candidates[i], candidates[j] = candidates[j], candidates[i]
    end

    AutoTeleportInitialCFrame = own.CFrame
    AutoTeleportSafeCFrame = CFrame.new(own.Position + Vector3.new(0,80,0))
    local safeCFrame = AutoTeleportSafeCFrame
    local unlimited = AutoTeleportUnlimited
    local amount = unlimited and #candidates or math.min(AutoTeleportCount, #candidates)

    AutoTeleportToken += 1
    local token = AutoTeleportToken
    State.AutoTeleport = true
    updateAutoTeleportButtons()
    Status.Text = unlimited and "AUTO TP: SCANNING ALL PLAYERS..." or ("AUTO TP: 0/"..amount)

    task.spawn(function()
        local processed = 0
        local index = 1
        local visited = {}
        while token == AutoTeleportToken and State.AutoTeleport do
            if not unlimited and processed >= amount then break end
            if not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                Status.Text = "AUTO TP STOPPED: CHARACTER CHANGED"
                break
            end
            local currentHum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if not currentHum or currentHum.Health <= 0 then
                Status.Text = "AUTO TP STOPPED: CHARACTER DIED"
                break
            end

            if index > #candidates then
                if unlimited then
                    
                    candidates = {}
                    for _, target in ipairs(Players:GetPlayers()) do
                        if target ~= LocalPlayer then
                            local ch = target.Character
                            local th = ch and ch:FindFirstChildOfClass("Humanoid")
                            local tr = ch and ch:FindFirstChild("HumanoidRootPart")
                            if th and th.Health > 0 and tr and not visited[target.UserId] then
                                table.insert(candidates, target)
                            end
                        end
                    end
                    if #candidates == 0 then
                        visited = {}
                        for _, target in ipairs(Players:GetPlayers()) do
                            if target ~= LocalPlayer then
                                local ch = target.Character
                                local th = ch and ch:FindFirstChildOfClass("Humanoid")
                                local tr = ch and ch:FindFirstChild("HumanoidRootPart")
                                if th and th.Health > 0 and tr then table.insert(candidates,target) end
                            end
                        end
                    end
                    for i = #candidates, 2, -1 do
                        local j = math.random(1, i)
                        candidates[i], candidates[j] = candidates[j], candidates[i]
                    end
                    index = 1
                    if #candidates == 0 then
                        Status.Text = "WAITING FOR AVAILABLE PLAYERS..."
                        task.wait(2)
                    end
                else
                    break
                end
            end

            local target = candidates[index]
            index += 1
            if target and target.Parent == Players then
                local targetCharacter = target.Character
                local targetRoot = targetCharacter and targetCharacter:FindFirstChild("HumanoidRootPart")
                local targetHum = targetCharacter and targetCharacter:FindFirstChildOfClass("Humanoid")
                if targetRoot and targetHum and targetHum.Health > 0 then
                    local currentRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                    if currentRoot then
                        local destination = getAutoTeleportDestination(targetRoot, safeCFrame)
                        if AutoTeleportMode == "Slide" and AutoTeleportPosition ~= "SAFE MODE" then
                            local ok, tween = pcall(function()
                                return TweenService:Create(currentRoot,
                                    TweenInfo.new(0.18, Enum.EasingStyle.Linear, Enum.EasingDirection.Out),
                                    {CFrame = destination})
                            end)
                            if ok and tween then
                                AutoTeleportTween = tween
                                tween:Play()
                                tween.Completed:Wait()
                                AutoTeleportTween = nil
                            end
                        else
                            pcall(function() currentRoot.CFrame = destination end)
                            task.wait(0.15)
                        end
                        
                        if AutoTeleportPosition == "SAFE MODE" and currentRoot.Parent then
                            pcall(function() currentRoot.CFrame = safeCFrame end)
                        end
                        if token ~= AutoTeleportToken or not State.AutoTeleport then return end
                        processed += 1
                        visited[target.UserId] = true
                        Status.Text = "Scan "..processed.." | "..target.DisplayName
                    end
                end
            end
            task.wait(0.12)
        end

        if token == AutoTeleportToken then
            local saved = AutoTeleportInitialCFrame
            local currentRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if currentRoot and saved then pcall(function() currentRoot.CFrame = saved end) end
            AutoTeleportInitialCFrame = nil
            AutoTeleportSafeCFrame = nil
            State.AutoTeleport = false
            updateAutoTeleportButtons()
            Status.Text = unlimited and "SCAN COMPLETE; RETURNING TO START POSITION" or
                ("COMPLETE: "..processed.."/"..amount.." PLAYERS; RETURNING TO START POSITION")
        end
    end)
end

local function stopAll()
    stopAutoTeleport(true)
    stopFloat(); stopJump(); stopAir(); stopRunSpeed(); stopWatch(); stopInfo()
    State.AllFriendLines=false
    State.SelectedFriendTarget=nil
    AllLinesBtn.Text="ALL FRIENDS: OFF"
    AllLinesBtn.BackgroundColor3=Color3.fromRGB(65,72,88)
    clearFriendLines()
    refreshFriendLines(false)
    ActiveMenu=nil
    updateMainLayout()
    Status.Text="ALL FEATURES DISABLED AND RESET"
    task.defer(renderPlayers)
end

local function startFloat()
    if not RootPart or not Humanoid or Humanoid.Health<=0 then Status.Text="CHARACTER IS NOT READY"; return end
    stopAir(); stopFloat(); State.Float=true
    FloatAttachment=Instance.new("Attachment"); FloatAttachment.Name="MT_FloatAttachment"; FloatAttachment.Parent=RootPart
    FloatVelocity=Instance.new("BodyVelocity"); FloatVelocity.Name="MT_FloatVelocity"; FloatVelocity.MaxForce=Vector3.new(0,math.huge,0); FloatVelocity.P=10000; FloatVelocity.Velocity=Vector3.new(0,FloatSpeed,0); FloatVelocity.Parent=RootPart
    connect("FloatLoop",RunService.Heartbeat:Connect(function()
        if not State.Float or not RootPart or not RootPart.Parent or not Humanoid or Humanoid.Health<=0 then stopFloat(); return end
        FloatVelocity.Velocity=Vector3.new(0,FloatSpeed,0)
    end))
    setState(FloatBtn,"FLOAT",true); Status.Text="FLOAT ENABLED: SLOW ASCENT"
end
local function startJump()
    stopJump(); State.InfiniteJump=true
    connect("JumpLoop",UserInputService.JumpRequest:Connect(function()
        if not State.InfiniteJump then return end
        local hum,root=parts()
        if hum and root and hum.Health>0 then
            hum:ChangeState(Enum.HumanoidStateType.Jumping)
            local v=root.AssemblyLinearVelocity
            root.AssemblyLinearVelocity=Vector3.new(v.X,math.max(v.Y,hum.JumpPower>0 and hum.JumpPower or 50),v.Z)
        end
    end))
    setState(JumpBtn,"INFINITE JUMP",true); Status.Text="INFINITE JUMP ENABLED"
end
local function startAir()
    if not RootPart or not Humanoid or Humanoid.Health<=0 then Status.Text="CHARACTER IS NOT READY"; return end
    stopFloat(); stopAir(); State.WalkOnAir=true
    AirPlatform=Instance.new("Part")
    AirPlatform.Name="MT_AirPlatform"
    AirPlatform.Size=Vector3.new(10,1,10)
    AirPlatform.Anchored=true
    AirPlatform.CanCollide=true
    AirPlatform.CanTouch=false
    AirPlatform.CanQuery=true
    AirPlatform.Transparency=1
    AirPlatform.CastShadow=false
    AirPlatform.TopSurface=Enum.SurfaceType.Smooth
    AirPlatform.BottomSurface=Enum.SurfaceType.Smooth
    
    local hipHeight=Humanoid.HipHeight or 2
    local platformY=RootPart.Position.Y-hipHeight-RootPart.Size.Y/2-0.12
    AirPlatform.CFrame=CFrame.new(RootPart.Position.X,platformY,RootPart.Position.Z)
    AirPlatform.Parent=workspace
    connect("AirLoop",RunService.Heartbeat:Connect(function()
        if not State.WalkOnAir or not RootPart or not RootPart.Parent or not AirPlatform or not AirPlatform.Parent then stopAir(); return end
        
        AirPlatform.CFrame=CFrame.new(RootPart.Position.X,platformY,RootPart.Position.Z)
    end))
    setState(AirBtn,"WALK ON AIR",true); Status.Text="WALK ON AIR ENABLED"
end
FloatBtn.Activated:Connect(function() if State.Float then stopFloat(); Status.Text="FLOAT DISABLED" else startFloat() end end)
JumpBtn.Activated:Connect(function() if State.InfiniteJump then stopJump(); Status.Text="INFINITE JUMP DISABLED" else startJump() end end)
AirBtn.Activated:Connect(function() if State.WalkOnAir then stopAir(); Status.Text="WALK ON AIR DISABLED" else startAir() end end)
RunSpeedBtn.Activated:Connect(function() if State.RunSpeed then stopRunSpeed(); Status.Text="RUN SPEED DISABLED" else startRunSpeed() end end)
StopBtn.Activated:Connect(stopAll)
local AutoTeleportOptions = {5, 15, 25, 35, 50, "UNLIMITED"}
local AutoTeleportOptionIndex = 1
AutoTeleportCountBtn.Activated:Connect(function()
    if State.AutoTeleport then Status.Text="STOP AUTO TP BEFORE CHANGING THE TARGET"; return end
    AutoTeleportOptionIndex += 1
    if AutoTeleportOptionIndex > #AutoTeleportOptions then AutoTeleportOptionIndex = 1 end
    local selected = AutoTeleportOptions[AutoTeleportOptionIndex]
    AutoTeleportUnlimited = selected == "UNLIMITED"
    if not AutoTeleportUnlimited then AutoTeleportCount = selected end
    AutoTeleportCountBtn.Text = "TARGET: "..tostring(selected)
end)
AutoTeleportStartBtn.Activated:Connect(function()
    if State.AutoTeleport then
        stopAutoTeleport(true)
        Status.Text = "AUTO TP STOPPED; RETURNING TO START POSITION"
    else
        startAutoTeleport()
    end
end)
AutoTeleportPositionBtn.Activated:Connect(function()
    if State.AutoTeleport then Status.Text="STOP AUTO TP BEFORE CHANGING THE POSITION"; return end
    if AutoTeleportPosition == "SAFE MODE" then
        AutoTeleportPosition = "FRONT"
    elseif AutoTeleportPosition == "FRONT" then
        AutoTeleportPosition = "BACK"
    else
        AutoTeleportPosition = "SAFE MODE"
    end
    AutoTeleportPositionBtn.Text = AutoTeleportPosition
end)
AutoTeleportModeBtn.Activated:Connect(function()
    if State.AutoTeleport then
        Status.Text = "STOP AUTO TP BEFORE CHANGING THE MODE"
        return
    end
    if AutoTeleportMode == "Teleport" then
        AutoTeleportMode = "Slide"
        AutoTeleportModeBtn.Text = "MOVE: SLIDE"
    else
        AutoTeleportMode = "Teleport"
        AutoTeleportModeBtn.Text = "MOVE: TP"
    end
end)
AllLinesBtn.Activated:Connect(toggleAllFriendLines)

local function makeInfo(target)
    if target==LocalPlayer or InfoObjects[target] then return end
    local character=target.Character
    local head=character and character:FindFirstChild("Head")
    if not head then return end

    local anchor=Instance.new("Part")
    anchor.Name="MT_InfoAnchor_"..target.UserId
    anchor.Size=Vector3.new(.2,.2,.2)
    anchor.Anchored=true
    anchor.CanCollide=false
    anchor.CanTouch=false
    anchor.CanQuery=false
    anchor.Transparency=1
    anchor.CFrame=CFrame.new(head.Position+Vector3.new(0,3.2,0))
    anchor.Parent=workspace

    local followConnection
    followConnection=RunService.Heartbeat:Connect(function()
        if not anchor.Parent or not target.Parent then
            if followConnection then followConnection:Disconnect() end
            return
        end
        local currentCharacter=target.Character
        local currentHead=currentCharacter and currentCharacter:FindFirstChild("Head")
        if currentHead then
            anchor.CFrame=CFrame.new(currentHead.Position+Vector3.new(0,3.2,0))
        end
    end)

    local billboard=Instance.new("BillboardGui")
    billboard.Name="MT_PlayerInfo"
    billboard.Adornee=anchor
    billboard.Size=UDim2.fromOffset(360,44)
    billboard.AlwaysOnTop=true
    billboard.LightInfluence=0
    billboard.MaxDistance=10000
    billboard.Parent=ScreenGui

    local infoText=Instance.new("TextLabel")
    infoText.Name="InfoText"
    infoText.Size=UDim2.new(1,0,0,24)
    infoText.Position=UDim2.fromOffset(0,0)
    infoText.BackgroundTransparency=1
    infoText.BorderSizePixel=0
    infoText.Text=target.DisplayName.." | @"..target.Name.." | "..tostring(target.AccountAge).." DAYS"
    infoText.TextColor3=Color3.fromRGB(255,255,255)
    infoText.TextStrokeColor3=Color3.fromRGB(0,0,0)
    infoText.TextStrokeTransparency=0.15
    infoText.Font=Enum.Font.GothamBold
    infoText.TextSize=14
    infoText.TextScaled=false
    infoText.TextWrapped=false
    infoText.TextXAlignment=Enum.TextXAlignment.Center
    infoText.TextYAlignment=Enum.TextYAlignment.Center
    infoText.Parent=billboard

    local friendsText=Instance.new("TextLabel")
    friendsText.Name="FriendsCount"
    friendsText.Size=UDim2.new(1,0,0,19)
    friendsText.Position=UDim2.fromOffset(0,24)
    friendsText.BackgroundTransparency=1
    friendsText.BorderSizePixel=0
    friendsText.Text="FRIENDS: COUNTING... | NEARBY: COUNTING..."
    friendsText.TextColor3=Color3.fromRGB(235,239,248)
    friendsText.TextStrokeColor3=Color3.fromRGB(0,0,0)
    friendsText.TextStrokeTransparency=0.2
    friendsText.Font=Enum.Font.GothamSemibold
    friendsText.TextSize=12
    friendsText.TextScaled=false
    friendsText.TextWrapped=false
    friendsText.TextXAlignment=Enum.TextXAlignment.Center
    friendsText.TextYAlignment=Enum.TextYAlignment.Center
    friendsText.Parent=billboard

    task.spawn(function()
        local friendSet = getFriendSet(target, false)
        if not friendSet then
            if friendsText.Parent then friendsText.Text = "FRIENDS: UNAVAILABLE" end
            return
        end
        local total = 0
        for _ in pairs(friendSet) do total += 1 end
        local serverTotal = countServerFriends(target, friendSet)
        if friendsText.Parent then
            friendsText.Text = "FRIENDS: "..total.." | IN SERVER: "..tostring(serverTotal)
        end
    end)

    InfoObjects[target]={
        UpdateServerCount=function()
            if friendsText.Parent then
                local friendSet = getFriendSet(target, false)
                local serverTotal = countServerFriends(target, friendSet)
                if serverTotal == nil then
                    friendsText.Text = "FRIENDS: UNAVAILABLE"
                else
                    local currentTotal = friendsText.Text:match("^FRIENDS: ([^|]+)") or "COUNTING..."
                    friendsText.Text = "FRIENDS: "..currentTotal.."| di server: "..serverTotal
                end
            end
        end,
        Destroy=function()
            if followConnection then pcall(function() followConnection:Disconnect() end) end
            pcall(function() billboard:Destroy() end)
            pcall(function() anchor:Destroy() end)
        end
    }
end
local function refreshInfo()
    if not State.ShowInfo then return end
    clearInfo()
    for _,plr in ipairs(Players:GetPlayers()) do makeInfo(plr) end
end
InfoBtn.Activated:Connect(function()
    if State.ShowInfo then stopInfo(); Status.Text="SHOW INFO DISABLED" else State.ShowInfo=true; InfoBtn.Text="SHOW INFO: ON"; InfoBtn.BackgroundColor3=Color3.fromRGB(27,145,105); refreshInfo(); Status.Text="SHOW INFO ENABLED: LABELS FOLLOW PLAYERS" end
end)

local function clearRows()
    for _,c in ipairs(PlayerScroll:GetChildren()) do
        if c ~= PlayerLayout and c ~= pad then c:Destroy() end
    end
end
local TPConfirmTimes={}
local TPConfirmWindow=0.85
local function teleportToPlayer(target)
    local tr=target and target.Character and target.Character:FindFirstChild("HumanoidRootPart")
    local own=LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if tr and own then
        local ok=pcall(function() own.CFrame=getFrontFacingCFrame(tr,3.5) end)
        Status.Text=ok and ("TELEPORTED TO "..string.upper(target.Name)) or "TELEPORT FAILED"
    else
        Status.Text="TARGET CHARACTER IS NOT AVAILABLE"
    end
end
local function showTPConfirmation(target)
    local oldDialog=Main:FindFirstChild("TPConfirmDialog")
    if oldDialog then oldDialog:Destroy() end
    local dialog=Instance.new("Frame")
    dialog.Name="TPConfirmDialog"; dialog.Size=UDim2.new(1,-28,0,76)
    dialog.Position=UDim2.new(0,14,0,48); dialog.BackgroundColor3=Color3.fromRGB(12,31,52)
    dialog.BackgroundTransparency=0; dialog.BorderSizePixel=0; dialog.ZIndex=80; dialog.Parent=Main
    corner(dialog,9); stroke(dialog)
    local prompt=label(dialog,"CONFIRM TELEPORT TO "..string.upper(target.DisplayName or target.Name).."?",UDim2.new(1,-14,0,28),UDim2.fromOffset(7,3),9,Color3.fromRGB(250,252,255))
    prompt.TextXAlignment=Enum.TextXAlignment.Center; prompt.ZIndex=81
    local no=button(dialog,"NO",UDim2.new(.47,0,0,27),UDim2.new(0,7,0,39),Color3.fromRGB(116,55,65),9)
    local yes=button(dialog,"YES, TP",UDim2.new(.47,0,0,27),UDim2.new(.53,-7,0,39),Color3.fromRGB(20,150,94),9)
    no.ZIndex=82; yes.ZIndex=82
    no.Activated:Connect(function() if dialog.Parent then dialog:Destroy() end; Status.Text="TELEPORT CANCELLED" end)
    yes.Activated:Connect(function() if dialog.Parent then dialog:Destroy() end; teleportToPlayer(target) end)
    task.delay(4,function() if dialog and dialog.Parent then dialog:Destroy() end end)
end

local function createRow(target, order)
    local row=Instance.new("Frame"); row.Name="Player_"..target.UserId; row.Size=UDim2.new(1,-2,0,47); row.BackgroundColor3=Color3.fromRGB(43,54,73); row.BorderSizePixel=0; row.LayoutOrder=order; row.Parent=PlayerScroll; corner(row,7)
    local names=label(row,target.DisplayName.."\n@"..target.Name,UDim2.new(1,-150,1,0),UDim2.fromOffset(8,0),10,Color3.fromRGB(239,243,252)); names.TextWrapped=true; names.Font=Enum.Font.GothamSemibold
    local watch=button(row,State.Watching==target and "STOP" or "WATCH",UDim2.fromOffset(44,27),UDim2.new(1,-148,.5,-13),Color3.fromRGB(58,88,137),8)
    local line=button(row,State.SelectedFriendTarget==target and "LINE ON" or "LINE",UDim2.fromOffset(44,27),UDim2.new(1,-98,.5,-13),Color3.fromRGB(145,48,55),8)
    local tp=button(row,"TP",UDim2.fromOffset(38,27),UDim2.new(1,-48,.5,-13),Color3.fromRGB(24,145,91),9)
    watch.Activated:Connect(function()
        if State.Watching==target then stopWatch(); Status.Text="CAMERA RETURNED TO YOUR CHARACTER" else
            local hum=target.Character and target.Character:FindFirstChildOfClass("Humanoid")
            if hum and workspace.CurrentCamera then State.Watching=target; workspace.CurrentCamera.CameraType=Enum.CameraType.Custom; workspace.CurrentCamera.CameraSubject=hum; Status.Text="Watch: "..target.Name else Status.Text="TARGET CHARACTER IS NOT AVAILABLE" end
        end
        renderPlayers()
    end)
    tp.Activated:Connect(function()
        local now=os.clock()
        local record=TPConfirmTimes[target.UserId]
        if record and now-record.first<=TPConfirmWindow then
            record.count+=1
            if record.count>=3 then
                TPConfirmTimes[target.UserId]=nil
                local dialog=Main:FindFirstChild("TPConfirmDialog")
                if dialog then dialog:Destroy() end
                teleportToPlayer(target)
                return
            end
        else
            record={first=now,count=1}
            TPConfirmTimes[target.UserId]=record
            showTPConfirmation(target)
        end
        if record.count==2 then Status.Text="TAP TP ONE MORE TIME QUICKLY TO SKIP CONFIRMATION" end
        task.delay(TPConfirmWindow+0.05,function()
            if TPConfirmTimes[target.UserId]==record then TPConfirmTimes[target.UserId]=nil end
        end)
    end)
    line.Activated:Connect(function()
        toggleSelectedFriendLines(target)
    end)
end
renderPlayers = function()
    clearRows(); local query=string.lower(Search.Text or ""); local count=0
    for _,target in ipairs(Players:GetPlayers()) do
        if target~=LocalPlayer then
            local hay=string.lower(target.Name.." "..target.DisplayName)
            if query=="" or string.find(hay,query,1,true) then count+=1; createRow(target,count) end
        end
    end
    if count==0 then
        local empty=label(PlayerScroll,"NO MATCHING PLAYERS FOUND.",UDim2.new(1,-10,0,32),UDim2.fromOffset(5,0),10,Color3.fromRGB(153,166,188)); empty.Name="EmptyMessage"
    end
end
Search:GetPropertyChangedSignal("Text"):Connect(renderPlayers)
RefreshBtn.Activated:Connect(function() renderPlayers(); Status.Text="PLAYER LIST REFRESHED" end)
ListBtn.Activated:Connect(function()
    if ActiveMenu == "Players" then
        ActiveMenu = nil 
    else
        ActiveMenu = "Players"
    end
    updateMainLayout()
end)
AutoTeleportBtn.Activated:Connect(function()
    if State.AutoTeleport then
        Status.Text="STOP AUTO TP BEFORE OPENING ANOTHER MENU"
        return
    end
    if ActiveMenu == "Auto" then
        ActiveMenu = nil 
    else
        ActiveMenu = "Auto"
    end
    updateMainLayout()
end)
Players.PlayerAdded:Connect(function(plr)
    if State.AllFriendLines or State.SelectedFriendTarget then
        watchFriendCharacter(plr)
        task.delay(1, function()
            if State.AllFriendLines or State.SelectedFriendTarget then refreshFriendLines(false) end
        end)
    end
    if PlayerArea.Visible then task.defer(renderPlayers) end
    if State.ShowInfo then
        task.defer(function()
            makeInfo(plr)
            refreshServerFriendCounts()
        end)
    end
end)
Players.PlayerRemoving:Connect(function(plr)
    if State.Watching==plr then stopWatch() end
    if InfoObjects[plr] then
        pcall(function() InfoObjects[plr].Destroy() end)
        InfoObjects[plr]=nil
    end
    if State.ShowInfo then task.defer(refreshServerFriendCounts) end
    FriendListCache[plr.UserId] = nil
    unwatchFriendCharacter(plr)
    for key, pair in pairs(FriendPairRegistry) do
        if pair.UserIdA == plr.UserId or pair.UserIdB == plr.UserId then
            FriendPairRegistry[key] = nil
            removeFriendLine(key)
        end
    end
    if State.SelectedFriendTarget == plr then
        State.SelectedFriendTarget = nil
        Status.Text = "SELECTED PLAYER LEFT THE SERVER"
    end
    if State.AllFriendLines or State.SelectedFriendTarget then
        task.defer(function() refreshFriendLines(false) end)
    else
        FriendLineRequestId += 1
        clearFriendLines()
    end
    if PlayerArea.Visible then task.defer(renderPlayers) end
end)

task.spawn(function()
    while ScreenGui.Parent do
        task.wait(5)
        if PlayerArea.Visible then renderPlayers() end
    end
end)

Footer=Instance.new("Frame")
Footer.Name="Footer"; Footer.Size=UDim2.new(1,-16,0,28); Footer.Position=UDim2.new(0,8,1,-31)
Footer.BackgroundTransparency=1; Footer.Parent=Main
local Disclaimer=label(Footer,"USE THIS TOOL WISELY AND RESPECT OTHER PLAYERS.",
    UDim2.new(1,-58,1,0),UDim2.fromOffset(0,0),6,Color3.fromRGB(235,246,255))
Disclaimer.TextWrapped=true
Disclaimer.TextXAlignment=Enum.TextXAlignment.Left
Disclaimer.TextTruncate=Enum.TextTruncate.None
local MiscBtn=button(Footer,"≡ MISC",UDim2.fromOffset(48,20),UDim2.new(1,-48,0,1),Color3.fromRGB(2,91,132),8)

MiscPanel=Instance.new("Frame")
MiscPanel.Name="MiscPanel"; MiscPanel.Size=UDim2.new(1,-16,0,112); MiscPanel.Position=UDim2.new(0,8,1,-143)
MiscPanel.BackgroundColor3=Color3.fromRGB(2,62,100); MiscPanel.BorderSizePixel=0
MiscPanel.Visible=false; MiscPanel.ZIndex=20; MiscPanel.Parent=Main; corner(MiscPanel,8); stroke(MiscPanel)
local AntiAFKBtn=button(MiscPanel,"ANTI-AFK: OFF",UDim2.new(1,-12,0,25),UDim2.fromOffset(6,6),Color3.fromRGB(2,119,160),9)
AntiAFKBtn.ZIndex=21
local OpacityText=label(MiscPanel,"OPACITY: 100%",UDim2.new(1,-12,0,16),UDim2.fromOffset(6,36),9,Color3.fromRGB(245,250,255))
OpacityText.ZIndex=21
local OpacityTrack=Instance.new("Frame"); OpacityTrack.Size=UDim2.new(1,-20,0,8); OpacityTrack.Position=UDim2.fromOffset(10,57)
OpacityTrack.BackgroundColor3=Color3.fromRGB(100,140,160); OpacityTrack.BorderSizePixel=0; OpacityTrack.Active=true; OpacityTrack.ZIndex=21; OpacityTrack.Parent=MiscPanel; corner(OpacityTrack,4)
local OpacityFill=Instance.new("Frame"); OpacityFill.Size=UDim2.new(0.75,0,1,0); OpacityFill.BackgroundColor3=Color3.fromRGB(72,202,228); OpacityFill.BorderSizePixel=0; OpacityFill.ZIndex=22; OpacityFill.Parent=OpacityTrack; corner(OpacityFill,4)
local Credit=label(MiscPanel,"made by ftropic - not for sale",UDim2.new(1,-12,0,18),UDim2.fromOffset(6,82),9,Color3.fromRGB(220,240,248))
Credit.ZIndex=21
local antiAFKEnabled=false
local opacityValue=0.75
local function applyBaseOpacity(a)
    local transparency=1-a
    Main.BackgroundTransparency=transparency
    Header.BackgroundTransparency=transparency
    if cover then cover.BackgroundTransparency=transparency end
    Controls.BackgroundTransparency=transparency
    if PlayerArea then PlayerArea.BackgroundTransparency=transparency end
    if AutoArea then AutoArea.BackgroundTransparency=transparency end
    if MiscPanel then MiscPanel.BackgroundTransparency=transparency end
end
local function setOpacityFromX(x)
    local a=math.clamp((x-OpacityTrack.AbsolutePosition.X)/math.max(OpacityTrack.AbsoluteSize.X,1),0.35,1)
    opacityValue=a
    OpacityFill.Size=UDim2.new(a,0,1,0)
    OpacityText.Text="OPACITY: "..math.floor(a*100).."%"
    applyBaseOpacity(a)
end
applyBaseOpacity(opacityValue)
OpacityText.Text="OPACITY: 75%"
local opacityDragging=false
OpacityTrack.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then
        opacityDragging=true; setOpacityFromX(input.Position.X)
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if opacityDragging and (input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseMovement) then
        setOpacityFromX(input.Position.X)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then opacityDragging=false end
end)
MiscBtn.Activated:Connect(function()
    miscOpen=not miscOpen
    updateMainLayout()
end)
local antiAFKToken=0
local antiAFKIdleConnection=nil
local function performAntiAFKAction()
    if not antiAFKEnabled then return end
    pcall(function()
        local virtualUser = game:GetService("VirtualUser")
        virtualUser:CaptureController()
        virtualUser:ClickButton2(Vector2.new(0, 0))
    end)
end
local function disableAntiAFK()
    antiAFKEnabled=false
    antiAFKToken+=1
    if antiAFKIdleConnection then
        pcall(function() antiAFKIdleConnection:Disconnect() end)
        antiAFKIdleConnection=nil
    end
    AntiAFKBtn.Text="ANTI-AFK: OFF"
    setButtonColor(AntiAFKBtn, Color3.fromRGB(2,119,160))
end
StopBtn.Activated:Connect(function()
    if antiAFKEnabled then disableAntiAFK() end
end)
AntiAFKBtn.Activated:Connect(function()
    if antiAFKEnabled then
        disableAntiAFK()
        Status.Text="ANTI-AFK DISABLED"
        return
    end

    antiAFKEnabled=true
    antiAFKToken+=1
    local myToken=antiAFKToken
    AntiAFKBtn.Text="ANTI-AFK: ON"
    setButtonColor(AntiAFKBtn, COLOR_ON)

    -- Event Idled lebih tepat daripada hanya menunggu interval tetap.
    local ok, connection = pcall(function()
        return LocalPlayer.Idled:Connect(function()
            if antiAFKEnabled and myToken==antiAFKToken then
                performAntiAFKAction()
            end
        end)
    end)
    if ok then antiAFKIdleConnection=connection end

    Status.Text="ANTI-AFK ENABLED"
    task.spawn(function()
        while antiAFKEnabled and myToken==antiAFKToken and ScreenGui.Parent do
            task.wait(240)
            if antiAFKEnabled and myToken==antiAFKToken then
                performAntiAFKAction()
            end
        end
    end)
end)

local Reopen=button(ScreenGui,"TH",UDim2.fromOffset(42,38),UDim2.new(0,12,.35,0),Color3.fromRGB(27,145,105),13); Reopen.Visible=false; Reopen.Name="ReopenButton"; Reopen.Font=Enum.Font.GothamBlack; stroke(Reopen)
Min.Activated:Connect(function() Main.Visible=false; Reopen.Visible=true end)
Reopen.Activated:Connect(function() Main.Visible=true; Reopen.Visible=false end)
draggable(Main,Header); draggable(Reopen,Reopen)
connect("CharacterAdded",LocalPlayer.CharacterAdded:Connect(function(character)
    stopAutoTeleport(false); stopFloat(); stopAir(); stopRunSpeed(); bindCharacter(character)
    task.wait(.8)
    if State.ShowInfo then refreshInfo() end
    if State.AllFriendLines or State.SelectedFriendTarget then
        rebuildLinesForPlayer(LocalPlayer)
    end
end))
connect("CharacterRemoving",LocalPlayer.CharacterRemoving:Connect(function()
    for key, pair in pairs(FriendPairRegistry) do
        if pair.UserIdA == LocalPlayer.UserId or pair.UserIdB == LocalPlayer.UserId then
            removeFriendLine(key)
        end
    end
end))
connect("CurrentCameraChanged",workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() if State.Watching then stopWatch() end end))
ScreenGui.AncestryChanged:Connect(function(_,parent)
    if parent==nil then
        stopAll()
        State.AllFriendLines=false
        State.SelectedFriendTarget=nil
        FriendLineRequestId+=1
        clearFriendLines()
        for n in pairs(Connections) do disconnect(n) end
    end
end)
print("[TropicHUB v"..VERSION.."] GUI READY. LAYOUT, ICONS, AND STATUS COLORS UPDATED.")
