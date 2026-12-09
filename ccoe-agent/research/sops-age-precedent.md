# sops-age(humphd)先例研究

日期:2026-12-10。线索:owner 粘贴的「sops-age + Vault 组合」方案,逐条对源码验证。

## 仓库基本面

- humphd/sops-age(David Humphrey,MIT),v4.0.2(2025-06-03),9 星,18 个月开发史,最后一次 push 2025-06-03
- **只解密**:README 通篇 decryptSops,无 encrypt 面;issue 搜「encrypted」零命中确认无加密面
- 依赖:age-encryption/typage 底层、@noble/ciphers(AES-GCM)、sshpk(SSH→age 转换)、zod、lodash、yaml、dotenv
- 8 源文件:age-key.ts/age.ts/cipher-noble.ts/decrypt.ts/index.ts/runtime.ts/sops-file.ts/ssh-to-age.ts
- 跨运行时:Node/Deno/Bun/browser,engines node>=18
- 测试:vitest 单测 + 四运行时冒烟(Node/Deno/Bun/Cloudflare)

## 判定:粘贴方案 vs 源码真相

| 粘贴说 | 源码真相 | 判 |
|---|---|---|
| sops-age 只支持 age | 是,只解 SOPS+age 加密的文件 | ✅ |
| Vault 存 age 私钥+运行时读取解密 | 库无 Vault 集成,Vault 纯属外部组合 | ✅ 组合可行 |
| 示例 `decryptSops({path, secretKey})` | decrypt.ts 的 DecryptOptions 确有 secretKey/keyPath | ✅ API 属实 |
| vault-client-typescript kvV2Read | 库无关,外部写法 | ✅ 纯外部胶水 |
| 「sops-age 只支持 age,不支持 Vault Transit」 | 是,且正与我们的既有裁定一致 | ✅ |

粘贴内容基本准确——它没把库说成有 Vault 集成,明说「不直接支持,可组合」。**唯一要修的**:粘贴建议 age 私钥「只在内存中短暂存在」——我们若真走 Vault 存 age 私钥路线,私钥必然持久落 Vault KV(非内存暂存),这是方案实质而非措辞。

## 源码机制(decrypt 链)

1. `decrypt(sops, {secretKey?, keyPath?})`:无 secretKey 时 findAllAgeKeys() 按 SOPS 惯例发现
2. **密钥发现优先级**(age-key.ts 实证):SSH 转换键(SOPS_AGE_SSH_PRIVATE_KEY_FILE → ~/.ssh/id_ed25519 → ~/.ssh/id_rsa)→ SOPS_AGE_KEY → SOPS_AGE_KEY_FILE → SOPS_AGE_KEY_CMD → 平台 keys.txt(macOS = ~/Library/Application Support/sops/age/keys.txt)
3. getSopsEncryptionKey:每个私钥推公钥,去 sops.age[] 匹配 recipient,命中者解数据密钥(age 盒)
4. decryptObject:递归遍历对象,ENC[AES256_GCM,...] 正则解析 → decryptAesGcm(AAD=Go 风格路径)
5. 类型还原:bool/bytes/float/int/str 五型

## 坑(先例 issue + 源码读出)

1. **MAC 不校验**:issue #1 open——解密后不算 MAC 对照,篡改检测缺失。解密成功≠文件未被改动。与我们 #108 判例同族(完整性面缺失)
2. **Cloudflare 打包炸**:issue #15 open——dotenv 的 `path` import 残留,浏览器/边缘运行时断
3. **SSH 私钥自动转换是密钥面放大器**:~/.ssh/id_ed25519 默认可解 SOPS 文件(SOPS 惯例,age-key.ts 实证)——金库键治理要把 SSH 私钥计入私钥面
4. **AGE-PLUGIN- 键不支持**(warn 跳过)——若金库未来用 age 插件键会静默失配
5. **9 星小库**(18 个月开发史,四运行时冒烟但社区小)——关键路径慎依赖,自用组合可用

## 与我们的关系

- 我们金库=SOPS+age(~/.ccoe),解密走 SOPS 官方 CLI(sops 命令),非此库
- 此库价值场景:**agent 进程内程序化解密**——如 eve-ccoe/ccoe-agent 的 sandbox.ts 或工具里,不 spawn sops CLI 直接 import 解密,免外部二进制依赖
- 若采用:Vault 存 age 私钥方案与我们无关(金库私钥仍走本地 keys.txt);真正可借的是 SOPS_AGE_KEY_CMD 钩子(按需命令取键)——比常驻 env 更干净
- 参见 [[ccoe-agent/adr/adr-0001-builtin-tools-and-real-bash]] 的 execFile 薄壳判定:此库是「不 spawn 外部 CLI」的备选项,但 9 星+MAC 缺失,暂不引入

## 引用

- README/decrypt.ts/age-key.ts/package.json 源码级验证(2026-12-10)
- issues #1(MAC open)/#15(cloudflare open)/#4(deno fixed)/#5(SOPS_AGE_KEY 默认,fixed)
