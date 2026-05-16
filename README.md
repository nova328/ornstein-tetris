# Ornstein Tetris

A fully-featured browser Tetris game created with help from [Ornstein-3.6-27B-MTP-NSC-ACE-SABER-GGUF @ Q4_K_M](https://huggingface.co/GestaltLabs/Ornstein3.6-27B-MTP-NSC-ACE-SABER-GGUF).

## Features Included

### Core Gameplay
- All 7 Tetrominoes (I, O, T, S, Z, J, L) with authentic colors
- SRS Rotation System with full wall kick tables for I-pieces and other pieces
- 7-Bag Randomizer — ensures fair piece distribution
- Ghost Piece — translucent preview showing where the piece will land
- Lock Delay — pieces don't instantly lock, allowing slides (with 15 move resets)

### Controls

| Key | Action |
|-----|--------|
| ← → | Move left/right (with DAS auto-repeat) |
| ↑ X | Rotate clockwise |
| Z | Rotate counter-clockwise |
| ↓ | Soft drop (+1 pt per cell) |
| Space | Hard drop (+2 pts per cell) |
| C / Shift | Hold piece |
| P / Esc | Pause |

### Scoring & Progression
- Line scores: 100 / 300 / 500 / 800 × level (for 1–4 lines)
- Tetris bonus for clearing 4 lines at once
- Combo system with escalating bonuses
- Level up every 10 lines cleared, increasing drop speed

### Visual Polish
- Gradient highlights and shadows on each block
- Line-clear flash animation
- Glowing board border effect
- Clean side panels for Hold, Next (4 pieces), Score, Level, and Lines

### Audio
- Synthesized sound effects via Web Audio API for moves, rotations, drops, clears, Tetris, level-ups, and game over

## Llama.cpp Server Settings

The model was run with the following settings:

```bash
./server \
    --model /path/to/Ornstein3.6-27B-MTP-NSC-ACE-SABER-Q4_K_M.gguf \
    --n-gpu-layers 999 \
    --ctx-size 131072 \
    --cache-type-k q8_0 \
    --cache-type-v q4_0 \
    --spec-type draft-mtp --spec-draft-p-min 0.75 --spec-draft-n-max 3 \
    --cont-batching \
    --jinja \
    --flash-attn on \
    --temp 0.7 \
    --top-p 0.8 \
    --top-k 20 \
    --presence-penalty 1.5 \
    --min-p 0.00 \
    --no-mmap --no-cache-prompt --ctx-checkpoints 0 --checkpoint-every-n-tokens -1 \
    --reasoning on --chat-template-kwargs '{"preserve_thinking": true}'
```

MTP (Multi-Token Prediction) speculative decoding PR: [ggml-org/llama.cpp#22673](https://github.com/ggml-org/llama.cpp/pull/22673)
