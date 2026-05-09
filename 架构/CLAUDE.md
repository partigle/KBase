# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Prompt Engineering + LLM Application** for intelligent meeting summary analysis and structured summarization. The system uses scenario-aware prompts and automated quality evaluation to generate standardized meeting summaries for enterprises.

**Key Characteristics:**
- Scenario-aware prompts (8+ meeting types with customized prompts)
- Multi-dimensional quality evaluation (BERTScore, ROUGE, scenario-specific metrics)
- Cost optimization through token tracking and model selection
- Modular architecture with fully decoupled components
- **Integrated prompt optimization and evaluation workflow** - Prompt optimization tools and evaluators are merged in the same library for streamlined development

## Architecture

### Directory Structure

The codebase follows a numbered directory structure for clear separation of concerns:

```
Meeting_Summary_System/
├── 01_prompt_library/          # Prompt templates and management
│   ├── system_prompts/         # Global system prompts (all scenarios share general_rules.md)
│   ├── user_prompts/           # Scenario-specific prompts (versioned: v1.0_basic.md, etc.)
│   ├── optimizers/             # Prompt optimization tools (merged with evaluation workflow)
│   └── optimization_projects/  # Active prompt optimization experiments
├── 02_evaluation_library/      # Quality evaluation tools and metrics
├── 03_workspace/               # Runtime outputs (reports, temp files, project workspace)
├── 04_tools_and_scripts/       # Utility scripts and tools
├── 05_configuration/           # System configuration (API keys, model configs)
├── 06_logs/                    # Logging system
└── 07_documentation/           # Project documentation (guides, history, technical, reports)
```

### Core Components

**1. Three-Layer Prompt Architecture:**
- **System Layer** (`01_prompt_library/system_prompts/`): Global rules, role definitions (single shared file)
- **User Layer** (`01_prompt_library/user_prompts/`): Scenario-specific instructions (versioned)
- **Variable Layer**: Dynamic content injection (meeting transcripts)

**2. Integrated Optimization & Evaluation Workflow:**

 [package-structure.mdc](../../lynse/summary-prompt-debugger/example/.cursor/rules/package-structure.mdc) The system merges prompt optimization and evaluation into a streamlined workflow:

**Step 1: Generate Summaries**
```bash
# Use LLM client to generate summary with current prompt
python 04_tools_and_scripts/utility_functions/llm_client.py \
  --model qwen \
  --prompt 01_prompt_library/optimization_projects/meeting/prompt.md \
  --source 01_prompt_library/optimization_projects/meeting/source.md \
  --output 03_workspace/temp_files/output.md
```

**Step 2: Evaluate Quality**
```bash
# Evaluate using smart coverage evaluator (recommended)
python 02_evaluation_library/evaluation_scripts/smart_coverage_evaluator.py \
  03_workspace/temp_files/output.md \
  01_prompt_library/optimization_projects/meeting/target.md \
  --json > eval_results.json
```

**Step 3: Optimize Prompt**
```bash
# Use prompt optimizer to iteratively improve
python 01_prompt_library/optimizers/prompt_optimizer.py \
  --source 01_prompt_library/optimization_projects/meeting/source.md \
  --target 01_prompt_library/optimization_projects/meeting/target.md \
  --prompt 01_prompt_library/optimization_projects/meeting/prompt.md \
  --max-iterations 10
```

**3. Multi-Evaluator Strategy** (`02_evaluation_library/evaluation_scripts/`):

The system provides specialized evaluators for different scenarios:
- **smart_coverage_evaluator.py** (Recommended): Intelligent key info extraction with semantic matching (45-56% coverage accuracy)
- **auto_evaluator.py**: BERTScore + ROUGE + scenario-specific metrics (for product weekly, strategy, board meetings)
- **scenario_aware_evaluator.py**: Advanced scenario-aware evaluation with configuration
- **multi_dimension_evaluator.py**: For interview summaries with specialized metrics
- **base_evaluator.py**: Base class for custom evaluators

See `02_evaluation_library/evaluation_scripts/EVALUATOR_MIGRATION.md` for evaluator evolution history.

**4. Cost Management** (`04_tools_and_scripts/evaluation_scripts/token_calculator.py`):
- Token calculation using `tiktoken` for OpenAI models
- Cost estimation for multiple models (GPT-4, Claude-3, domestic models)
- Model comparison and monthly cost prediction

### Key Design Patterns

- **Scenario-Aware System**: Different prompts and evaluation metrics for different meeting types
- **Modular Design**: All components (prompts, evaluation, tools) are fully decoupled
- **Dataclass Results**: Evaluation results use `@dataclass` for structured output
- **Regex-based Metrics**: Scenario-specific evaluation uses pattern matching (tables, dates, action items, etc.)
- **Black-Box Optimization**: Prompts must not contain target-specific content; use `04_tools_and_scripts/utility_functions/blackbox_checklist.py` to validate

### Prompt Optimization Workflow

**Creating a New Optimization Project:**

Each project in `01_prompt_library/optimization_projects/` must contain:
- **prompt.md**: The prompt template to optimize
- **source.md**: Source meeting transcript (test data)
- **target.md**: Reference summary (ground truth for evaluation)
- **experiments/**: Iteration history (optional)
- **README.md**: Project documentation (optional)

**Standard Optimization Cycle:**

```bash
# 1. Create new experiment
mkdir -p 01_prompt_library/optimization_projects/my_scenario
cp source.md target.md prompt.md 01_prompt_library/optimization_projects/my_scenario/

# 2. Validate black-box compliance
python 04_tools_and_scripts/utility_functions/blackbox_checklist.py \
  01_prompt_library/optimization_projects/my_scenario/prompt.md

# 3. Generate summary
python 04_tools_and_scripts/utility_functions/llm_client.py \
  --model qwen \
  --prompt 01_prompt_library/optimization_projects/my_scenario/prompt.md \
  --source 01_prompt_library/optimization_projects/my_scenario/source.md \
  --output 03_workspace/temp_files/test_output.md

# 4. Evaluate quality
python 02_evaluation_library/evaluation_scripts/smart_coverage_evaluator.py \
  03_workspace/temp_files/test_output.md \
  01_prompt_library/optimization_projects/my_scenario/target.md \
  --json

# 5. Iterate based on evaluation results
# Edit prompt.md and repeat steps 2-4
```

## Development Commands

### Complete Optimization Workflow

```bash
# 1. Validate prompt follows black-box principles
python 04_tools_and_scripts/utility_functions/blackbox_checklist.py \
  01_prompt_library/optimization_projects/meeting/prompt.md

# 2. Generate summary with specific model
python 04_tools_and_scripts/utility_functions/llm_client.py \
  --model qwen \
  --prompt 01_prompt_library/optimization_projects/meeting/prompt.md \
  --source 01_prompt_library/optimization_projects/meeting/source.md \
  --output 03_workspace/temp_files/generated.md

# 3. Evaluate quality (recommended: smart coverage evaluator)
python 02_evaluation_library/evaluation_scripts/smart_coverage_evaluator.py \
  03_workspace/temp_files/generated.md \
  01_prompt_library/optimization_projects/meeting/target.md \
  --json

# 4. Compare multiple evaluators
python 02_evaluation_library/evaluation_scripts/compare_summaries.py \
  03_workspace/temp_files/generated.md \
  01_prompt_library/optimization_projects/meeting/target.md \
  --output json
```

### Token Cost Analysis

```bash
# Estimate costs for meetings
python 04_tools_and_scripts/evaluation_scripts/token_calculator.py \
  --model gpt-4 \
  --words 10000

# Compare model costs
python 04_tools_and_scripts/evaluation_scripts/token_calculator.py \
  --model gpt-4 \
  --words 10000 \
  --compare
```

### Python API Usage

```python
# Generate summary with LLM client
from 04_tools_and_scripts.utility_functions.llm_client import LLMClient

client = LLMClient(config_path='05_configuration/models_config.yaml')
summary = client.generate_summary(
    prompt_path='01_prompt_library/optimization_projects/meeting/prompt.md',
    source_path='01_prompt_library/optimization_projects/meeting/source.md',
    model='qwen'
)

# Evaluate with smart coverage evaluator
import subprocess
import json

result = subprocess.run([
    'python', '02_evaluation_library/evaluation_scripts/smart_coverage_evaluator.py',
    'generated.md', 'target.md', '--json'
], capture_output=True, text=True)
eval_data = json.loads(result.stdout)
print(f"Coverage: {eval_data['key_info_coverage']['coverage_ratio']:.2%}")
print(f"ROUGE-L: {eval_data['rouge_l']['rouge_l']:.4f}")

# Use scenario-aware evaluator for specific meeting types
from 02_evaluation_library.evaluation_scripts.auto_evaluator import MeetingSummaryEvaluator

evaluator = MeetingSummaryEvaluator(scenario='产品周会')
result = evaluator.evaluate(reference, summary, original_length=10000)
print(f"Overall score: {result.overall_score:.4f}")
```

## Working with Prompts

### Loading Prompts

Prompts are stored as Markdown files. System prompts define global rules, user prompts define scenario-specific behavior.

```python
from pathlib import Path

def load_prompt(scenario: str, version: str = 'v1.0'):
    """Load a scenario-specific prompt"""
    prompt_dir = Path('01_prompt_library/user_prompts') / scenario
    prompt_file = list(prompt_dir.glob(f'{version}*.md'))[0]
    return prompt_file.read_text(encoding='utf-8')

# Load system prompt
system_prompt = Path('01_prompt_library/system_prompts/general_rules.md').read_text(encoding='utf-8')

# Load user prompt for product weekly meeting
user_prompt = load_prompt('product_weekly', 'v1.0')
```

### Scenario-Specific Metrics

Each scenario has unique evaluation metrics defined in `MeetingSummaryEvaluator.SCENARIO_METRICS`:

- **产品周会**: Feature tracking completeness, owner clarity, timeline accuracy, risk identification, actionability
- **战略会议**: Strategic objective clarity, key initiative clarity, milestone reasonableness, resource matching
- **董事会**: Decision record accuracy, financial data precision, voting result integrity, compliance

## Supported Models

### OpenAI Models
- `gpt-4`, `gpt-4-turbo`, `gpt-4o`, `gpt-3.5-turbo`

### Anthropic Models
- `claude-3-opus`, `claude-3-sonnet`, `claude-3-haiku`

### Domestic Models (China)
- `ernie-bot`, `qwen-turbo`, `hunyuan`

### Evaluation Models (for Prompt Assessment)

The system uses the following models specifically for **evaluating and optimizing prompts**:

| Model | Provider | Primary Use | Strengths |
|-------|----------|-------------|-----------|
| **QWEN MAX** | Alibaba Cloud | General meeting summary evaluation | Strong Chinese understanding, excellent reasoning |
| **GLM-4.7** | Zhipu AI | Multi-dimensional metric calculation | Multilingual support, strong long-text processing |
| **Deepseek 3.2** | Deepseek | Cost-effective evaluation | High cost-performance, fast response |
| **Deepseek R1** | Deepseek | Deep reasoning and quality analysis | Enhanced reasoning, complex analysis |

**Model Selection Strategy:**
- **Primary**: Deepseek R1 (for complex evaluation and prompt optimization)
- **Fallback**: QWEN MAX (reliable Chinese understanding)
- **Cost-Optimized**: Deepseek 3.2 (for large-scale batch evaluation)
- **Standard**: GLM-4.7 (for routine evaluation tasks)

Load evaluation models via:
```python
from 05_configuration.model_loader import get_model_for_task, get_all_models

# Get model for specific task type
model = get_model_for_task('complex')  # Returns Deepseek R1
model = get_model_for_task('lightweight')  # Returns Deepseek 3.2

# Get all evaluation models
all_models = get_all_models()
```

Configuration file: `05_configuration/evaluation_models.json`

Model pricing is defined in `TokenCalculator.PRICING` and updated as of 2025-01-12.

### LLM Client for Summary Generation (Updated 2025-01-31)

**Important Enhancement**: The `llm_client.py` now supports **DashScope native API** to handle large files (>30K tokens) that exceed the OpenAI compatibility mode's 30,720 token limit.

#### Available Models in `llm_client.py`

| Model Key | API Type | Max Input Tokens | Use Case | Command |
|-----------|----------|------------------|----------|---------|
| **qwen-native** | DashScope Native SDK | **262,144** (256K) | ✅ **Recommended for large files** | `--model qwen-native` or `--model 1` |
| deepseek | OpenAI-compatible | 128,000 | Complex reasoning tasks | `--model deepseek` or `--model 2` |
| glm | OpenAI-compatible | 128,000 | Multilingual content | `--model glm` or `--model 3` |
| qwen | OpenAI-compatible | 30,720 | Small files (<30K) | `--model qwen` or `--model 5` |
| openai | OpenAI API | 128,000 | High quality (expensive) | `--model openai` or `--model 4` |

#### Usage Examples

**For large files (>30K tokens)** - Use Qwen Native API:
```bash
python 04_tools_and_scripts/utility_functions/llm_client.py \
  --config 05_configuration/models_config.yaml \
  --model qwen-native \
  --prompt prompt.md \
  --source large_file.txt \
  --output summary.md
```

**For standard files (<30K tokens)** - Any model works:
```bash
python 04_tools_and_scripts/utility_functions/llm_client.py \
  --model qwen \
  --prompt prompt.md \
  --source file.txt \
  --output summary.md
```

**Using shortcut numbers**:
```bash
# 1 = qwen-native (recommended)
# 2 = deepseek
# 3 = glm
# 4 = openai
# 5 = qwen (compatibility mode)

python 04_tools_and_scripts/utility_functions/llm_client.py \
  --model 1 \
  --prompt prompt.md \
  --source file.txt \
  --output summary.md
```

#### Performance Comparison (Tested on 60K token file)

| Model | Input Tokens | Time | Coverage | Quality |
|-------|-------------|------|----------|---------|
| **qwen-native** | 59,692 (100%) | 56.96s | Complete | ⭐⭐⭐⭐⭐ |
| deepseek | 51,366 (97%) | 85.48s | Nearly complete | ⭐⭐⭐⭐⭐ |
| qwen (compatible) | 16,511 (31%) | 57.65s | Partial | ⭐⭐⭐⭐ |

#### Key Implementation Details

The LLM client automatically detects the `api_type` in the model configuration:
- **`dashscope-native`**: Uses DashScope Python SDK (`pip install dashscope`)
- **OpenAI-compatible**: Uses HTTP requests to OpenAI-compatible endpoints

This allows seamless switching between different API types while maintaining a unified interface.

## File Naming Conventions

- **Prompts**: `{version}_{description}.md` (e.g., `v1.0_basic.md`)
- **Evaluation Reports**: `prompt_{prompt_id}_{model}_{date}.md`
- **Summary Reports**: `{scenario}_{date}_{client_id}_summary.md`

## Important Notes

- The system uses Chinese as the primary language (README, directory names, comments)
- Token estimation for Chinese text: ~1.5 tokens/character
- Ideal compression ratio for summaries: 10-20:1 (original:summary)
- Scenario-specific metrics use regex patterns to check for tables, dates, action items, financial data, etc.
- **Black-box optimization is critical**: Always validate prompts with `blackbox_checklist.py` before testing to ensure they don't contain target-specific content
- **Evaluator selection**: Use `smart_coverage_evaluator.py` for general evaluation (45-56% accuracy), `auto_evaluator.py` for scenario-specific metrics (product weekly, strategy, board meetings)
- **Optimization project structure**: All active prompt optimization work should be in `01_prompt_library/optimization_projects/` following the standard structure (prompt.md, source.md, target.md)
- When adding new meeting scenarios, update both `01_prompt_library/user_prompts/` and `MeetingSummaryEvaluator.SCENARIO_METRICS`

### Recent Improvements (2025-01-31)

**1. Qwen Native API Support** (`04_tools_and_scripts/utility_functions/llm_client.py`):
- **Problem**: OpenAI compatibility mode limits input to 30,720 tokens
- **Solution**: Added DashScope native SDK support via `api_type: "dashscope-native"` configuration
- **Result**: Can now process files up to 256K tokens (tested with 60K token files)
- **Performance**: 56.96 seconds for 59,692 input tokens (vs 85.48s for DeepSeek)

**2. Auto-Generate Skill Enhancement** (`.claude/commands/auto-generate.md`):
- **Feature**: After generating prompts, automatically uses qwen-max to generate summaries
- **Workflow**: Scene Detection → Prompt Generation → **Auto Summary (qwen-native)** → Save Results
- **Benefit**: End-to-end automation from transcript to structured summary

**3. Model Configuration Update** (`05_configuration/models_config.yaml`):
- Added `qwen-native` model with native API support
- Updated shortcuts: `1` = qwen-native (recommended), `2` = deepseek, etc.
- Added `max_input_tokens` configuration for all models
- Set default model to `qwen-native` for optimal large file handling

### Understanding the Optimization Projects

The `01_prompt_library/optimization_projects/` directory contains active prompt development work:

- **best_prompt/**: Current best-performing interview summary prompt with experiments history
- **meeting/**: General meeting summary prompt
- **weekly_meeting/**: Product weekly meeting specific prompt
- **interview/**: Interview summary prompt

Each project follows the structure:
```
project_name/
├── prompt.md              # Current prompt version
├── source.md              # Test input (meeting transcript)
├── target.md              # Ground truth output
├── experiments/           # Iteration history
│   └── experiment_XXX/
│       ├── prompt.md
│       ├── README.md
│       └── iterations/
└── reports/               # Evaluation reports
```

### Evaluator Selection Guide

Choose the right evaluator based on your use case:

| Use Case | Recommended Evaluator | Accuracy | Notes |
|----------|---------------------|----------|-------|
| **General evaluation** | `smart_coverage_evaluator.py` | 45-56% | Best balance of accuracy and semantic understanding |
| **Product weekly** | `auto_evaluator.py` with scenario='产品周会' | N/A | Custom metrics: features, owners, timelines, risks |
| **Strategy meetings** | `auto_evaluator.py` with scenario='战略会议' | N/A | Custom metrics: objectives, initiatives, milestones |
| **Board meetings** | `auto_evaluator.py` with scenario='董事会' | N/A | Custom metrics: decisions, financial data, voting |
| **Interviews** | `multi_dimension_evaluator.py` | N/A | Specialized for interview summaries |
| **Custom scenarios** | Extend `base_evaluator.py` | N/A | Create scenario-specific evaluators |
