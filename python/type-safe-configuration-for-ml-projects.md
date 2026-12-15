# Type-Safe Configuration for ML Projects

Configuration controls data paths, model architecture, training schedules and deployment. Parse external YAML or environment variables into a typed object at the boundary, then validate ranges and cross-field constraints before expensive work begins.

## Pydantic example

```python
from pydantic import BaseModel, Field

class TrainConfig(BaseModel):
    learning_rate: float = Field(gt=0, le=1)
    batch_size: int = Field(gt=0, le=4096)
    epochs: int = Field(gt=0)
    precision: str = "fp32"

    def model_post_init(self, context):
        if self.precision not in {"fp32", "fp16", "bf16"}:
            raise ValueError("unsupported precision")
```

Pin the Pydantic major version because validation APIs differ. Keep secrets outside ordinary configuration and record the resolved non-secret config with each experiment.

## Testing and pitfalls

Test invalid boundaries, missing and unknown fields, migrations and serialization. A schema-valid configuration can still be scientifically nonsensical; add domain checks such as tokenizer/model compatibility. Never log API keys.

Further reading: [Pydantic models](https://docs.pydantic.dev/latest/concepts/models/) · [Hydra](https://hydra.cc/docs/intro/)
