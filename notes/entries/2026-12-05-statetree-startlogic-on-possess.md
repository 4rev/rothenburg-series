title: bStartAILogicOnPossess starts your StateTree before your data exists
date: 2026-12-05
tags: AI, StateTree, C++
summary: UStateTreeAIComponent can start logic the moment a spawned pawn is possessed. For a pawn you configure after spawning, that is before your gameplay data is written. The fix is to gate the start on a readiness flag and call StartLogic yourself.
---
We spawn citizens with `SpawnActor<ACitizenCharacter>()` and `AutoPossessAI = Spawned`. Each one gets a `UStateTreeAIComponent` on its AI controller, driving schedule and trait behavior. Early on, the tree sometimes ran with a citizen that had no occupation, no schedule, and no traits — as if it were still a template, not the person it was meant to be.

**The cause:** `AutoPossessAI = Spawned` makes `OnPossess` fire inside `SpawnActor` itself, before the call even returns the pointer to the caller. Our setup code — `InitializeCitizen()`, which fills in the citizen's data table row, schedule, and appearance — only runs after `SpawnActor` hands back that pointer. `bStartAILogicOnPossess` looks like the right switch for "start the tree when the pawn is ready." It actually means "start the tree the instant the controller takes the pawn," which for a spawned pawn is strictly earlier than any data we set on it.

**The fix:** don't start the tree from `OnPossess`. Gate it behind a flag that only becomes true once real data is in place, and start it from there instead:

```cpp
// CitizenCharacter.h
bool bCitizenDataReady = false;

// CitizenCharacter.cpp — end of InitializeCitizen()
bCitizenDataReady = true;
if (ACitizenAIController* AIC = Cast<ACitizenAIController>(GetController()))
{
    AIC->StartCitizenLogic();
}

// CitizenAIController.cpp
void ACitizenAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);
    const ACitizenCharacter* Citizen = Cast<ACitizenCharacter>(InPawn);
    if (Citizen && Citizen->bCitizenDataReady)
    {
        StartCitizenLogic(); // re-possession case: data already valid
    }
}

void ACitizenAIController::StartCitizenLogic()
{
    if (StateTreeAI && !StateTreeAI->IsRunning())
    {
        StateTreeAI->StartLogic();
    }
}
```

`OnPossess` still checks the flag, because re-possession — the player releasing a citizen back to AI — happens after the data already exists. Only the first-time spawn path needs the deferred call from `InitializeCitizen()`.

**How to spot it:** log inside `OnPossess` and compare the timestamp to your first data-setup call on the same pawn. If `OnPossess` logs first, any logic you start there is working on empty data.

**The rule:** for a pawn configured after spawning, start StateTree logic from the point your data becomes valid, never from `OnPossess`.
