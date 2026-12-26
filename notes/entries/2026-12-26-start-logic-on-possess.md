title: bStartAILogicOnPossess does nothing for a StateTree AI component
date: 2026-12-26
tags: C++, AI, StateTree
summary: Our AI controller set the usual auto-start flag and still had to call StartLogic by hand. The real risk was calling it one step too early, on a citizen with no schedule data yet.
---
A freshly spawned citizen sometimes stood still after being possessed by its AI controller, instead of walking to its first schedule target. A citizen that the player had possessed and later let go always behaved correctly.

**The cause:** `ACitizenAIController` sets `bStartAILogicOnPossess = true` in its constructor, but that flag does nothing for a `UStateTreeAIComponent`. The tree only starts when something calls `StateTreeAI->StartLogic()` directly. We do call it directly, from `OnPossess`. The trap is in when `OnPossess` fires.

`OnPossess` runs during `SpawnActor`, before `CitizenGeneratorSubsystem::SpawnCitizens` calls `InitializeCitizen()` on the new pawn. At that point `InhabitantData.SeasonalSchedule` is still empty, because nothing has built it yet. If the tree started there, its first task would ask the schedule component for a destination and get an empty entry back:

```cpp
FScheduleEntry UCitizenScheduleComponent::GetCurrentEntry(ESeason Season) const
{
    const FInhabitantData* Data = GetData();
    if (!Data || Data->SeasonalSchedule.IsEmpty())
    {
        return FScheduleEntry{};
    }
    ...
}
```

An empty entry has `DestinationBuilding == None`. `FStateTreeMoveToScheduleTargetTask::EnterState` treats that as "go idle" and succeeds right away, so the citizen never gets a second chance to read real data from that state.

**The fix:** gate the start on real data, and start the tree from two places.

```cpp
void ACitizenAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);
    const ACitizenCharacter* Citizen = Cast<ACitizenCharacter>(InPawn);
    if (Citizen && Citizen->bCitizenDataReady)
    {
        StartCitizenLogic();
    }
}
```

`bCitizenDataReady` is false until `InitializeCitizen()` sets it. On a fresh spawn, `OnPossess` sees it false and does nothing. `InitializeCitizen()` builds the real schedule, sets the flag, then calls `StartCitizenLogic()` itself. On re-possession the flag is already true, so `OnPossess` starts the tree right there. `StartCitizenLogic()` checks `!StateTreeAI->IsRunning()` first, so calling it from both places never starts the tree twice.

**How to spot it:** turn on the console variable `Village.CitizenAI.Debug`. `OnPossess` and `EnterState` both log through it. `CitizenGeneratorSubsystem` logs its own "Spawned:" line right after `InitializeCitizen()` returns. If `EnterState` logs for a citizen before that citizen's "Spawned:" line appears, the tree started on empty data.

**Rule:** a component that is spawned together with its data is not guaranteed to have that data yet. Start AI logic from the call that finishes the data, not from `OnPossess`.
