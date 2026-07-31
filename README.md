# ai-inference

gRPC control plane for deploying inference engines (vLLM via KServe's HuggingFace runtime, Triton) onto Kubernetes. Emits KServe InferenceService CRs from a versioned protobuf schema.

## Layout
- proto/ — API + model-config schema
- generated/ — gRPC stubs (committed)
- adapters.py — per-engine logic (modelFormat/protocolVersion derivation, engine_params handling)
- cr_builder.py — schema -> InferenceService
- server.py — the gRPC service (Deploy/Configure/GetStatus/Delete)
- dryrun.py — offline proof: schema -> CR, no cluster needed

## Verify offline
python dryrun.py
