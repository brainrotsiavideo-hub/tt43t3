--[[ 
      GEMINI HUB V4 ULTIMATE
 AutoFarm | AutoQuest | AutoTP
 AutoClick | Auto Codes
 Kill All Raid NPC
 Sea 1 • Sea 2 • Sea 3
 PC & Mobile
 Draggable UI
--]]

---------------- CONFIG ----------------
_G.AutoFarm = false
_G.Distance = 6
---------------------------------------

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local Player = Players.LocalPlayer

---------------- DRAG ----------------
local function MakeDraggable(frame)
 local drag, dragInput, startPos, startMouse

 frame.InputBegan:Connect(function(i)
  if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
   drag = true
   startMouse = i.Position
   startPos = frame.Position
   i.Changed:Connect(function()
    if i.UserInputState == Enum.UserInputState.End then drag = false end
   end)
  end
 end)

 frame.InputChanged:Connect(function(i)
  if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
   dragInput = i
  end
 end)

 UIS.InputChanged:Connect(function(i)
  if i == dragInput and drag then
   local delta = i.Position - startMouse
   frame.Position = UDim2.new(
    startPos.X.Scale,
    startPos.X.Offset + delta.X,
    startPos.Y.Scale,
    startPos.Y.Offset + delta.Y
   )
  end
 end)
end

---------------- GUI ----------------
local Gui = Instance.new("ScreenGui",game.CoreGui)
local Main = Instance.new("Frame",Gui)
Main.Size = UDim2.new(0,260,0,300)
Main.Position = UDim2.new(0.5,-130,0.4,0)
Main.BackgroundColor3 = Color3.fromRGB(20,20,20)
Main.Active = true
MakeDraggable(Main)

local function Btn(txt,y)
 local b=Instance.new("TextButton",Main)
 b.Size=UDim2.new(0.9,0,0,35)
 b.Position=UDim2.new(0.05,0,0,y)
 b.BackgroundColor3=Color3.fromRGB(40,40,40)
 b.Text=txt
 b.TextColor3=Color3.new(1,1,1)
 b.Font=Enum.Font.SourceSansBold
 b.TextSize=18
 return b
end

local AutoFarmBtn=Btn("AUTO FARM: OFF",20)
local CodeBtn=Btn("RESGATAR CÓDIGOS",65)
local RaidBtn=Btn("KILL ALL RAID",110)

---------------- CODES ----------------
local Codes={
 "SUB2GAMERROBOT_EXP1","SUB2GAMERROBOT_RESET1",
 "SUB2NOOBMASTER123","SUB2UNCLEKIZARU",
 "AXIORE","BIGNEWS","STRAWHATMAINE",
 "TANTAIGAMING","FUDD10","FUDD10_V2"
}

CodeBtn.MouseButton1Click:Connect(function()
 for _,c in pairs(Codes) do
  pcall(function()
   game.ReplicatedStorage.Remotes.Redeem:InvokeServer(c)
  end)
 end
end)

---------------- KILL RAID ----------------
RaidBtn.MouseButton1Click:Connect(function()
 for _,v in pairs(workspace.Enemies:GetChildren()) do
  if string.find(v.Name,"Raid") and v:FindFirstChild("Humanoid") then
   v.Humanoid.Health=0
  end
 end
end)

---------------- TOGGLE ----------------
AutoFarmBtn.MouseButton1Click:Connect(function()
 _G.AutoFarm=not _G.AutoFarm
 AutoFarmBtn.Text=_G.AutoFarm and "AUTO FARM: ON" or "AUTO FARM: OFF"
end)

---------------- QUEST ----------------
function GetQuest()
 local Lv=Player.Data.Level.Value

 if Lv<=9 then return {"Bandit","BanditQuest1",1}
 elseif Lv<=14 then return {"Trainee","BanditQuest2",1}
 elseif Lv<=29 then return {"Monkey","JungleQuest",1}
 elseif Lv<=44 then return {"Gorilla","JungleQuest",2}
 elseif Lv<=59 then return {"Pirate","BuggyQuest1",1}
 elseif Lv<=74 then return {"Brute","BuggyQuest1",2}
 elseif Lv<=89 then return {"Desert Bandit","DesertQuest",1}
 elseif Lv<=99 then return {"Desert Officer","DesertQuest",2}
 elseif Lv<=119 then return {"Snow Bandit","SnowQuest",1}
 elseif Lv<=134 then return {"Snowman","SnowQuest",2}
 elseif Lv<=149 then return {"Chief Petty Officer","MarinefordQuest",1}
 elseif Lv<=174 then return {"Sky Bandit","SkyQuest",1}
 elseif Lv<=199 then return {"Dark Master","SkyQuest",2}
 elseif Lv<=224 then return {"Prisoner","PrisonQuest",1}
 elseif Lv<=249 then return {"Dangerous Prisoner","PrisonQuest",2}
 elseif Lv<=274 then return {"Toga Warrior","ColosseumQuest",1}
 elseif Lv<=299 then return {"Gladiator","ColosseumQuest",2}
 elseif Lv<=324 then return {"Military Soldier","MagmaQuest",1}
 elseif Lv<=374 then return {"Military Spy","MagmaQuest",2}
 elseif Lv<=399 then return {"Fishman Warrior","FishmanQuest",1}
 elseif Lv<=449 then return {"Fishman Commando","FishmanQuest",2}
 elseif Lv<=474 then return {"God's Guard","SkyIslandQuest",1}
 elseif Lv<=524 then return {"Shanda","SkyIslandQuest",2}
 elseif Lv<=549 then return {"Royal Squad","RoyalQuest",1}
 elseif Lv<=624 then return {"Royal Soldier","RoyalQuest",2}
 elseif Lv<=649 then return {"Galley Pirate","GalleyQuest",1}
 elseif Lv<=699 then return {"Galley Captain","GalleyQuest",2}
 elseif Lv<=724 then return {"Raider","Area1Quest",1}
 elseif Lv<=774 then return {"Mercenary","Area1Quest",2}
 elseif Lv<=799 then return {"Swan Pirate","Area2Quest",1}
 elseif Lv<=849 then return {"Factory Staff","Area2Quest",2}
 elseif Lv<=899 then return {"Marine Lieutenant","MarineQuest2",1}
 elseif Lv<=949 then return {"Marine Captain","MarineQuest2",2}
 elseif Lv<=999 then return {"Zombie","ZombieQuest",1}
 elseif Lv<=1049 then return {"Vampire","ZombieQuest",2}
 elseif Lv<=1099 then return {"Snow Trooper","SnowMountainQuest",1}
 elseif Lv<=1149 then return {"Winter Warrior","SnowMountainQuest",2}
 elseif Lv<=1199 then return {"Lab Subordinate","IceSideQuest",1}
 elseif Lv<=1249 then return {"Horned Warrior","IceSideQuest",2}
 elseif Lv<=1299 then return {"Magma Ninja","FireSideQuest",1}
 elseif Lv<=1349 then return {"Lava Pirate","FireSideQuest",2}
 elseif Lv<=1399 then return {"Ship Deckhand","ShipQuest1",1}
 elseif Lv<=1449 then return {"Ship Engineer","ShipQuest1",2}
 elseif Lv<=1499 then return {"Ship Steward","ShipQuest2",1}
 elseif Lv<=1524 then return {"Pirate Millionaire","PortTownQuest",1}
 elseif Lv<=1549 then return {"Pistol Billionaire","PortTownQuest",2}
 elseif Lv<=1574 then return {"Dragon Crew Warrior","HydraQuest",1}
 elseif Lv<=1599 then return {"Dragon Crew Archer","HydraQuest",2}
 else return {"Candy Rebel","CandyQuest",1}
 end
end

---------------- AUTOFARM LOOP ----------------
task.spawn(function()
 while task.wait() do
  if _G.AutoFarm then
   pcall(function()
    local HRP=Player.Character.HumanoidRootPart

    if not Player.PlayerGui.Main.Quest.Visible then
     local q=GetQuest()
     game.ReplicatedStorage.Remotes.CommF_:InvokeServer("StartQuest",q[2],q[3])
    end

    for _,v in pairs(workspace.Enemies:GetChildren()) do
     if v.Name==GetQuest()[1] and v:FindFirstChild("Humanoid") then
      HRP.CFrame=v.HumanoidRootPart.CFrame*CFrame.new(0,_G.Distance,0)
     end
    end
   end)
  end
 end
end)
