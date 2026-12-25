# Таблица наблюдений — Практика 2

| Эксперимент | Изменения в коде | Команда запуска | mean_reward | SR | Δ mean_reward | Δ SR | Время | Поведение |
|---|---|---|---|---|---|---|---|---|
| baseline | — | Colab: NUM_ENVS=1024, MAX_ITERS=1001 | ~1473 | 9/10 | — | — | ~10.8 мин | Рука дотягивается до куба, поднимает, в большинстве эпизодов несёт к цели |
| max_iters_500 | — | python3 train.py --max_iters 500 --exp_name max_iters_500 | ~426 | 0/10 | −~1047 (−71%) | −9/10 | 11.7 мин | Рука двигается к кубу, но не захватывает; куб остаётся на столе, до цели не доносится |
| box_target_strong | env_cfg.reward_config.scales.box_target = 40.0 | python3 train.py --exp_name box_target_strong | 750.86 | 0/10 | −~722 (−49%) | −9/10 | 21.5 мин | Рука двигается к кубу, но не захватывает; куб остаётся на столе |
| qpos_strong | env_cfg.reward_config.scales.robot_target_qpos = 30.0 | python3 train.py --exp_name qpos_strong | 4473.92 | 0/10 | +~3001 (+204%) | −9/10 | 22.1 мин | Робот стоит неподвижно в стартовой позе, к кубу не тянется; куб остаётся на столе |
| no_floor_collision_x10 | env_cfg.reward_config.scales.no_floor_collision = 2.5 | python3 train.py --exp_name no_floor_collision_x10 | 817.34 | 0/10 | −~656 (−44.5%) | −9/10 | 24.0 мин | Рука двигается к кубу, но не захватывает; куб остаётся на столе |