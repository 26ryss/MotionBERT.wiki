## trainの実行コマンド
- データセットはdata/walking/...に配置
- lossとaccの推移グラフを出力するディレクトリとなるvisを作成する
```
srun -p a -t 50:00 --gres=gpu:2 --mem 32GB python train_walking.py --config configs/walking/MB_ft_walking.yaml --pretrained checkpoint/pretrain/MB_release --checkpoint checkpoint/walking/FT_MB_release_MB_ft_walking --kcv true
```

