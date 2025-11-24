# Shadowing Bug Injection (Design Overview)

Shadowing bugs are a class of subtle semantic errors introduced by creating new locally scoped names that unintentionally override or obscure names defined in outer scopes, imported modules, or global configuration structures. Unlike simple syntactic or type errors, shadowing mistakes preserve Python’s validity—code continues to run, often producing superficially plausible outputs—while silently violating assumptions that other parts of the system rely on. This makes shadowing perfect for SWE-agent training: the perturbation is “close to the original,” easy to evaluate via tests, and requires meaningful reasoning to repair.

Traditional linters and static analyzers only catch a narrow subset of trivial shadowing cases (e.g., overriding a builtin). The technique defined here focuses exclusively on linter-evasive forms: shadowing inside closures, branch-local rebinding, dynamic import masking, alias collisions, and name reuse that subtly changes the type, behavior, or lifetime of a value. These bugs do not introduce any syntax errors or structural damage. Instead, they disrupt semantic invariants or usage patterns—for example: overriding a global configuration object with a local literal, rebinding a helper function only on certain branches, shadowing an imported parsing library with a string, or replacing an accumulator list with a scalar. Each such edit represents a minimal diff (often 2–6 tokens) but leads to behavior that diverges sharply from developer intent.

From a training perspective, shadowing bugs encourage models to internalize deeper program-analysis skills: name-resolution rules (“what symbol is actually being referenced here?”), dataflow reasoning, scoping, alias tracking, and contract inference across callsites. A capable SWE agent must observe failing tests, trace the execution path, identify the unintended overshadowed symbol, and propose a consistent fix—usually a rename or a removal of the rogue binding. This delivers a strong, focused gradient signal because the task requires conceptual understanding rather than mechanical rewriting.

Operationally, the shadowing-bug generator takes in a real function or module, identifies candidate names whose accidental reuse would be semantically harmful but syntactically allowed, and instructs an LLM to introduce exactly one such rebinding. The generated code remains valid, minimally altered, and testable; the induced failure is deterministic and localized. As a result, shadowing bugs form a high-quality category of adversarial training tasks: realistic, concise, learnable, and capable of exposing weaknesses in the model’s code-reasoning stack.

## How to Run

1.  **Environment Setup**: Ensure you are running on a Linux machine (e.g., Ubuntu) with Docker installed, as SWE-smith does not support macOS or Windows.

2.  **Configuration (.env)**:
    Create a `.env` file in the root of the repository. This setup uses a **Token-Only Authentication** strategy to ensure portability without SSH keys. This approach allows the system (and Docker containers) to clone private repositories/mirrors using your GitHub token.

    ```bash
    # .env
    SWESMITH_ORG_GH="<your-github-username>"
    SWESMITH_ORG_DH="<your-dockerhub-username>"
    GITHUB_TOKEN="<your-github-pat>"  # Required: Classic PAT with 'repo' scope
    MODEL="claude-sonnet-4-5"
    ```

3.  **Generate Bugs**:
    Run the generation script, ensuring the `.env` variables are loaded.

    ```bash
    export $(grep -v '^#' .env | xargs) && \
    python3 -m swesmith.bug_gen.shadowing.generate <repo_name> \
      --config_file configs/bug_gen/shadowing.yml \
      --model $MODEL \
      --n_bugs 1
    ```

    *   `<repo_name>`: The name of the repo as recognized by SWE-smith (e.g., `tkrajina__gpxpy.09fc46b3`).

    This will generate patch files and metadata in `logs/bug_gen/<repo_name>/`.
