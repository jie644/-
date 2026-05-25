# -
关于签到app
smart-attendance/
├── src/
│   ├── pages/
│   │   ├── employee/        # 员工端页面 (P1-P3)
│   │   │   ├── Login.tsx           # P1 登录页
│   │   │   ├── AttendanceHome.tsx  # P2 考勤首页
│   │   │   └── LocationCheckin.tsx # P3 定位签到页
│   │   └── admin/            # 管理端页面 (P4-P5)
│   │       ├── RuleConfig.tsx      # P4 规则配置页
│   │       └── Statistics.tsx      # P5 统计报表页
│   ├── data/mockData.ts     # Mock 数据
│   ├── types/index.ts       # TypeScript 类型
│   ├── App.tsx              # 主应用
│   └── main.tsx             # 入口文件
├── .gitignore               # Git 忽略配置
├── package.json             # 项目依赖
├── push-to-github.sh        # 一键推送脚本 🆕
└── ...其他配置文件
