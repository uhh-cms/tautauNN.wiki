```mermaid
graph TD
    training01("Training<br/><span style="font-size:12px;">fold=0, seed=1</span>")
    training0X
    training0N

    trainingX1
    trainingXX
    trainingXN

    training91
    training9X
    training9N

    ensemble0
    ensembleX
    ensemble9

    subgraph "fold = 0"
        training01 --> ensemble0
        training0X --> ensemble0
        training0N --> ensemble0
    end

    subgraph "fold = ..."
        trainingX1 --> ensembleX
        trainingXX --> ensembleX
        trainingXN --> ensembleX
    end

    subgraph "fold = 9"
        training91 --> ensemble9
        training9X --> ensemble9
        training9N --> ensemble9
    end


    ensemble0 --> EvaluateSkims
    ensembleX --> EvaluateSkims
    ensemble9 --> EvaluateSkims

    EvaluateSkims --> WriteDatacards
    WriteDatacards --> CreateWorkspaces

    subgraph "&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inference"
        CreateWorkspaces --> ResonantLimits
        ResonantLimits --> PlotResonantLimits
    end
```