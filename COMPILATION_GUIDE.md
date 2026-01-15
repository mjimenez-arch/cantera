# Compiling Cantera for ChemPlasKin

This fork of Cantera contains the necessary C++ modifications to couple with [ChemPlasKin](https://github.com/ShaoX96/ChemPlasKin). 
It does **not** contain the external dependencies (`BOLOS`, `muparser`) directly. You must fetch them before compiling.

## 1. Fetch External Dependencies
Before running `scons build`, you need to place the required libraries into `ext/`.

### BOLOS (Electron Boltzmann Solver)
1.  Clone CppBOLOS into `ext/bolos`:
    ```bash
    git clone https://github.com/ShaoX96/CppBOLOS.git ext/bolos
    ```

### muParser (Math Parser)
1.  Clone muParser into `ext/muparser`:
    ```bash
    git clone https://github.com/beltoforion/muparser.git ext/muparser
    ```

## 2. Compile Cantera
Once external libraries are in place:
```bash
scons build -j4
```

---

## 3. AI Assistance Strategy (Antigravity)
If you are using **Antigravity** (Google's AI Agent) to manage this project, here is the recommended workflow.

### Recommended Model
use **Gemini 2.0 Pro** (or "User Pro") for these tasks.
*   **Why?**: This project involves complex C++ compilation linking and large file context. Smaller "Flash" models may hallucinate compilation flags or miss subtle include path errors.

### Prompting Guide
When initializing a new workspace with Antigravity, you can use this prompt:

> "I have cloned this `cantera` fork. Please read `COMPILATION_GUIDE.md` and then Setup the environment for me. This means:
> 1. Clone the missing dependencies (BOLOS, muparser) into `ext/`.
> 2. Run the scons build command."

 This allows the agent to do the "manual labor" of fetching dependencies without you needing to store them in your git history.
