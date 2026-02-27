# Jeff Skills

个人 Cursor Agent Skills 集合，用于在不同项目中复用专业领域知识和工作流。

## 技能列表

### douyin-script-generator

生成「80岁老年程序员」抖音短视频搞笑脚本。用于创作「老李/老王」系列的段子脚本，包括回光返照改bug、职场PUA、日常对话等系列。

**使用场景**：当用户要求创作短视频脚本、段子、剧情时使用。

**目录结构**：
```
douyin-script-generator/
├── SKILL.md              # 主技能说明
└── references/           # 参考资料
    ├── characters.md     # 完整角色设定
    ├── templates.md     # 分镜模板和AI提示词
    └── examples.md      # 已完成的脚本示例
```

## 使用方法

将需要的 skill 目录复制到以下位置之一：

- **个人技能**：`~/.cursor/skills/skill-name/`
- **项目技能**：`.cursor/skills/skill-name/` 或 `.codebuddy/skills/skill-name/`
