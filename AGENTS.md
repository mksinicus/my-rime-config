# AGENTS.md — Rime 用户配置

- schema 改名或删除后，要手动清理 `build/` 中的旧产物（如旧 `<schema_id>.schema.yaml`、`<schema_id>.prism.bin`）。`rime_deployer --build` 不会自动删除旧文件。
- 每次产生需要重新部署的变动时，先删掉整个 `build` 目录。如果文件被占用导致删除失败，不强行删，放弃。
- 在安卓上进行间接同步时，先清理真实用户目录中除 `.userdb` 文件夹以外的全部内容，再把同步目录从远端拉取的内容复制过去。
- 目录结构与部署方式见 `README.md`。
