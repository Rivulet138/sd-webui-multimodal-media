# Forge Neo Adaptation

This fork adapts sd-webui-multimodal-media for sd-webui-forge-neo.

## Scope

- Removes hardcoded references to the missing `sd-webui-MultiModal` extension path.
- Resolves Qwen TTS UI assets from the actual extension directory.

## Validation

- Static scan confirms no remaining runtime `sd-webui-MultiModal` path references outside adaptation documentation.
- Modified Python files compile under the Forge Neo Python environment.
