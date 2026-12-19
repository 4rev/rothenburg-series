title: OnPossess fires before your spawner finishes setting up the pawn
date: 2026-12-19
tags: C++, AI, StateTree
summary: Our StateTree citizens could start acting on default data. AAIController::OnPossess runs inside SpawnActor, before our own setup call on the new pawn.
---
We spawn citizens from a subsystem. One line calls `World->SpawnActor<ACitizenCharacter>(...)`. The next line calls `Citizen->InitializeCitizen(InhabitantData)` to give the new pawn its real data: name, age, occupation, schedule.

**What we saw:** if the AI controller started its StateTree logic as soon as it possessed the pawn, the tree ran before the pawn had any inhabitant data. No occupation, no schedule, nothing to do.

**The cause:** the citizen's `AutoPossessAI` is "Placed in World or Spawned", so `AAIController::OnPossess` runs synchronously inside `SpawnActor`. `OnPossess` returns, and `SpawnActor` returns, before our own `InitializeCitizen()` call ever runs. Our project notes flag `bStartAILogicOnPossess` (set true in the controller's constructor) as unreliable for a `UStateTreeAIComponent`. Reliable or not, it would not fix the real problem: anything started from `OnPossess` sees the pawn before its real data is set.

**The fix:** gate the start behind a data-ready flag, and start the logic from the initializer, not from `OnPossess`.

```cpp
// CitizenCharacter.h
bool bCitizenDataReady = false;

// CitizenCharacter.cpp — InitializeCitizen()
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
        StartCitizenLogic(); // re-possession: data is already valid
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

On first spawn, `OnPossess` sees `bCitizenDataReady == false` and does nothing. `InitializeCitizen()` sets the flag and starts the tree itself, once real data is in place. Later, if the player drops the citizen and the AI takes it back, `OnPossess` fires again. This time the flag is already true, so it restarts the tree right there.

**How to spot it:** the project has a `Village.CitizenAI.Debug` console variable that logs every `OnPossess` call on the citizen AI controller. Turn it on and watch a fresh spawn: the `OnPossess` log line always appears first, before the spawner's own setup call has run — so any logic fired straight from `OnPossess` is racing the pawn's own data.

**Rule:** never start AI logic in `OnPossess` for a pawn that needs more setup after spawning. Gate the start behind a flag your own initializer sets.
