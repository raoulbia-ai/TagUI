---
description: Implement a feature using TDD workflow
argument-hint: ""
---

Implement Feature: $ARGUMENTS

## TDD Implementation Workflow

### Phase 1: Test First (RED)
1. Use tdd-orchestrator to write failing tests
2. Define expected behavior
3. Create test fixtures
4. Commit failing tests

### Phase 2: Minimal Implementation (GREEN)
Use appropriate specialist agents:
- backend-architect for design
- api-developer for endpoints
- tagui-integration-expert for TagUI code
- llm-prompt-engineer for LLM features

Write minimal code to pass tests.

### Phase 3: Refactor (CLEAN)
- Improve code quality
- Ensure tests still pass
- Add documentation
- Code review

### Phase 4: Integration
- Run full test suite
- Integration testing
- Update OpenAPI docs
- Prepare for deployment

Begin with RED phase: Write tests first.
