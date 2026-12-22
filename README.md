# pi0.5 for a robot arm

Made for the Reality Check hackathon in London, 28–29 November 2026, with the Cre A Team.

## What it does
pi0.5 is an AI model that goes straight from camera images and a written instruction to robot movements.
Here it is fine-tuned to pick up bolts, nuts and washers with a simulated robot arm.

- **It sees:** 3 cameras, the position of the arm and the instruction
- **It gives:** the next positions of the 6 joints and the gripper
- **The code around the model:** `policy/pi05_rc.py`, which keeps every movement small and safe

## Links
- Trained model: [pi05-rc-v3](https://huggingface.co/mc2722/pi05-rc-v3)
- Training data, 3,067 simulated attempts: [rc-sim-all-v3](https://huggingface.co/datasets/mc2722/rc-sim-all-v3)
- The full story and the result: [rc-hybrid-policy](https://github.com/margot2722/rc-hybrid-policy)

## Credits
- Base model: pi0.5, by Physical Intelligence
- `rc_sdk/`, `examples/`, `scripts/`: the Reality Check starter kit
- Starter instructions: [STARTER_README.md](STARTER_README.md)
