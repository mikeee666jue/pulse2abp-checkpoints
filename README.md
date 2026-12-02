# pulse2abp checkpoints

Trained weights for [pulse2abp](https://github.com/mikeee666jue/pulse2abp): models that sample arterial
blood pressure waveforms from the pulse (PPG), a general model over ABP, PPG and ECG, and a reference model
that is given each earlier blood-pressure reading together with the PPG recorded with it. The code, the
result tables and how each model was trained are in that repository; the table numbers below refer to its
README.

| File | Stage | Model | Training step kept | Seed | Results |
|---|---:|---|---:|---:|---|
| `b1/best.pt` | 1 | B1 regression, PPG to ABP | 5,000 of 100,000 | 0 | Table 1 |
| `m1/best.pt` | 1 | M1 diffusion, PPG to ABP | 5,000 of 100,000 | 0 | Table 1 |
| `m3/best.pt` | 1 | M3 diffusion with the calibration reading | 30,000 of 100,000 | 0 | Tables 1, 4, 5 |
| `b1_s15k/best.pt` | 1 | B1, second round (15,000 steps) | 1,000 of 15,000 | 0 | Table 3 |
| `m1_s15k/best.pt` | 1 | M1, second round | 6,000 of 15,000 | 0 | Table 3 |
| `m3_s15k/best.pt` | 1 | M3, second round | 11,000 of 15,000 | 0 | Table 3 |
| `m1_s15k_seed1/best.pt` | 1 | M1, second round, seed 1 | 8,000 of 15,000 | 1 | Table 3 |
| `m1_linear_s15k/best.pt` | 1 | M1 with flow matching (`--path linear`) | 11,000 of 15,000 | 0 | Table 3 |
| `m1_linear_s15k_seed1/best.pt` | 1 | M1 with flow matching, seed 1 | 8,000 of 15,000 | 1 | Table 3 |
| `g1/best.pt` | 2 | general generator over ABP, PPG and ECG | 56,000 of 60,000 | 0 | Tables 6 to 11 |
| `g1_seed1/best.pt` | 2 | general generator, seed 1 | 56,000 of 60,000 | 1 | Table 6 |
| `g1_abpw/best.pt` | 2 | general generator, ABP from PPG trained more often | 60,000 of 60,000 | 0 | Table 6 |
| `g1_abpw_seed1/best.pt` | 2 | the same, seed 1 | 54,000 of 60,000 | 1 | Table 6 |
| `s_ppg/best.pt` | 2 | one mask only: PPG visible | 15,000 of 15,000 | 0 | Table 6 |
| `g1_ft_ppg/best.pt` | 2 | `g1` trained further on that mask | 3,500 of 5,000 | 0 | Table 6 |
| `g1_twin/best.pt` | 2 | regression twin of `g1` | 6,000 of 60,000 | 0 | Tables 6 to 11 |
| `g1_twin/last.pt` | 2 | regression twin of `g1`, last step instead of the kept one | 60,000 of 60,000 | 0 | Tables 9 to 11 (twin at step 60,000) |
| `r1_num/best.pt` | 3 | reference model, the control: one reading as two numbers | 1,000 of 15,000 | 0 | Tables 12 to 15 |
| `r1_ppg/best.pt` | 3 | reference model: one reading together with its PPG | 5,000 of 15,000 | 0 | Tables 12 to 15 |
| `r1_ppg_noattn/best.pt` | 3 | the same without the attention layer | 4,000 of 15,000 | 0 | Tables 12, 13 |
| `r1_ppg_robust/best.pt` | 3 | `r1_ppg` trained with readings that can be wrong | 6,000 of 15,000 | 0 | Tables 12, 13 |
| `r3_num/best.pt` | 3 | up to three readings as numbers | 1,000 of 15,000 | 0 | Tables 12, 13 |
| `r3_ppg/best.pt` | 3 | up to three readings with their PPGs | 7,000 of 15,000 | 0 | Tables 12, 13 |
| `p1_num/best.pt` | 3 | one reading from the past, told its age | 2,000 of 15,000 | 0 | Tables 14, 15 |
| `p1_num_noage/best.pt` | 3 | the same, not told the age | 5,000 of 15,000 | 0 | Tables 14, 15 |
| `p1_ppg/best.pt` | 3 | one past reading with its PPG, told its age | 8,000 of 15,000 | 0 | Tables 14, 15 |
| `p3_num/best.pt` | 3 | up to three past readings as numbers, told their ages | 6,000 of 15,000 | 0 | Tables 14, 15 |
| `p3_ppg/best.pt` | 3 | up to three past readings with their PPGs, told their ages | 10,000 of 15,000 | 0 | Tables 14, 15 |
| `p1_num_seed1/best.pt` | 3 | `p1_num`, second training seed | 2,000 of 15,000 | 1 | Table 14 |
| `p1_ppg_seed1/best.pt` | 3 | `p1_ppg`, second training seed | 8,000 of 15,000 | 1 | Table 14 |
| `p1_ppg_robust/best.pt` | 3 | `p1_ppg` trained with readings that can be wrong | 4,000 of 15,000 | 0 | Tables 14, 18, 22 |
| `p1_ppg_gen/best.pt` | 3 | `p1_ppg` as a generator | 15,000 of 15,000 | 0 | Tables 16, 17, 20, 22 |
| `p1_ppg_gen_robust/best.pt` | 3 | the generator trained with readings that can be wrong | 15,000 of 15,000 | 0 | Tables 16, 17, 20, 22 |
| `p1_ppg_gen_s45k/best.pt` | 3 | the generator with three times the training | 36,000 of 45,000 | 0 | Tables 16, 17, 20 |
| `p1_ppg_gen_robust_s45k/best.pt` | 3 | the robust generator with three times the training | 33,000 of 45,000 | 0 | Tables 16, 17, 20 |

Each `best.pt` is the checkpoint the training script kept: the lowest validation MAP CRPS in stage 1, the
lowest validation loss over random masks in stage 2, the lowest validation MAP error with all references
given in stage 3 (for the four generators `p1_ppg_gen*`, the lowest validation MAP CRPS of their draws).
The stage 3 models are regressions that return one prediction, except those four generators, which
return draws.
`g1_twin/last.pt` is the twin's final step, included because it fills gaps much better than its kept
checkpoint (see the pulse2abp README).

Not included: the PaPaGei arms (M2), whose files contain the weights of the PaPaGei encoder; PPG2ABP
trained on our split (Tables 23 to 27), whose file of 165 MB is over GitHub's limit of 100 MB per file;
training state for resuming; the data.

## Use

Each file is a dictionary saved with `torch.save`: `model` and `ema` (weights; evaluate `ema`), `args`
(the training options), `step`, and `select` (the score that chose it). Load them with the pulse2abp code:

    git clone https://github.com/mikeee666jue/pulse2abp
    git clone https://github.com/mikeee666jue/pulse2abp-checkpoints
    cd pulse2abp

    # stage 1 (B1, M1, M3)
    python scripts/evaluate.py --data $DATA --ckpt ../pulse2abp-checkpoints/m3/best.pt --cal fixed --out results/m3.json
    # stage 2 (g1, g1_twin, ...), data prepared with --ecg
    python scripts/evaluate_general.py --data $DATA3 --ckpt ../pulse2abp-checkpoints/g1/best.pt \
        --target abp --visible ppg --out results/general/g1/abp_from_ppg.json
    # stage 3 (r and p runs); --cal past needs the recording order, see scripts/add_segment_order.py
    python scripts/evaluate_ref.py --data $DATA --ckpt ../pulse2abp-checkpoints/r1_ppg/best.pt \
        --out results/refcal/r1_ppg/fixed.json
    python scripts/evaluate_ref.py --data $DATA --ckpt ../pulse2abp-checkpoints/p1_ppg/best.pt --cal past --gap 30 \
        --out results/refcal/p1_ppg/past_g30.json
    # a stage 3 generator, 19 draws and 50 sampling steps by default (--k, --steps)
    python scripts/evaluate_ref.py --data $DATA --ckpt ../pulse2abp-checkpoints/p1_ppg_gen_s45k/best.pt --cal past --gap 30 \
        --out results/refcal/p1_ppg_gen_s45k/past_g30.json

or in Python, from inside the pulse2abp folder:

    from p2a.evalcore import load_checkpoint     # stage 1
    from p2a.general import load_general         # stage 2
    from p2a.refcal import load_ref              # stage 3
    model, args = load_checkpoint("../pulse2abp-checkpoints/m3/best.pt", "cpu")
    model, args = load_general("../pulse2abp-checkpoints/g1/best.pt", "cpu")
    model, args = load_ref("../pulse2abp-checkpoints/r1_ppg/best.pt", "cpu")

The files hold pickled Python objects, so `torch.load` needs `weights_only=False`, as the loaders above
use; load files only from a source you trust. `SHA256SUMS` lists the checksum of every file
(`shasum -a 256 -c SHA256SUMS`). The data path stored in `args` has the user name replaced by `USER`; it is
not used when loading.

Data: PulseDB (VitalDB subset). Models trained on it inherit its terms; see the PulseDB repository.
