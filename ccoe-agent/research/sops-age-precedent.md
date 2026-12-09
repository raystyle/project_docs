# sops-age(humphd)先例研究

日期:2026-12-10(修订:同日,发现 sops-age 已在 ccoe_cli 热路径)。线索:owner 粘贴的「sops-age + Vault 组合」方案,逐条对源码验证。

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
| Vault 存 age 私钥+运行时读取解密 | 库无 Vault 集成,Vault 是外部组合 | ✅ 组合可行 |
| 示例 `decryptSops({path, secretKey})` | decrypt.ts 的 DecryptOptions 确有 secretKey/keyPath | ✅ API 属实 |
| vault-client-typescript kvV2Read | 库无关,外部写法 | ✅ 纯外部胶水 |
| 「sops-age 只支持 age,不支持 Vault Transit」 | 是,且正与我们的既有裁定一致 | ✅ |

粘贴内容基本准确——它没把库说成有 Vault 集成,明说「不直接支持,可组合」。**唯一要修的**:粘贴建议 age 私钥「只在内存中短暂存在」——我们若真走 Vault 孔 age 私钥路线,私钥必然持久落 Vault KV(非内存暂存),这是方案实质而非措辞。

## 源码机制(decrypt 链)

1. `decrypt(sops, {secretKey?, keyPath?})`:无 secretKey 时 findAllAgeKeys() 按 SOPS 惯例发现
2. **密钥发现优先级**(age-key.ts 实证):SSH 转换键(SOPS_AGE_SSH_PRIVATE_KEY_FILE → ~/.ssh/id_ed25519 → ~/.ssh/id_rsa)→ SOPS_AGE_KEY → SOPS_AGE_KEY_FILE → SOPS_AGE_KEY_CMD → 平台 keys.txt(macOS = ~/Library/Application Support/sops/age/keys.txt)
3. getSopsEncryptionKey:每个私钥推公钥,去 sops.age[] 匹配 recipient,命中者解数据密钥(age 盒)
4. decryptObject:递归遍历对象,ENC[AES256_GCM,...] 正则解析 → decryptAesGcm(AAD=Go 风格路径)
5. 类型还原:bool/bytes/float/int/str 五型

## 坑(先例 issue + 源码读出)

1. **MAC 不校验**:issue #1 open——解密后不算 MAC 对照,篡改检测检测缺失。解密成功≠文件未被改动。与我们 #108 判例同族(完整性面缺失)
2. **Cloudflare 打包炸**:issue #15 open——dotenv 的 `path` import 残留,浏览器/边缘运行时断
3. **SSH 私钥自动转换是密钥面放大器**:~/.ssh/id_ed25519 默认可解 SOPS 文件(SOPS 惯例,age-key.ts 实证)——金库键治理要把 SSH 私钥计入私钥面
4. note
5. **AGE-PLUGIN- 键不支持**(warn 轸跳过)——若金库未来用 age 插件键会静默失配
6. **9 星小库**(18 个月开发史,四运行时冒烟但社区小)——关键路径慎依赖,自用组合可用

## 与我们的关系(修订:热路径实证)

- **已在生产热路径**:ccoe_cli 四文件(vault.ts/lan.ts/device.ts/grant.ts)import decryptSops;读取链=decryptSops(text, {secretKey, fileType:'yaml'}) 纯 TS 内存解密,写入走 sops 官方 CLI(SOPS_AGE_KEY 注入身份)——正式 [[herdr-ccoe/decisions/decision-0006]] 的「读取走 sops-age 纯 TS 内存解密(热路径零子进程)」设计。**本笔记早前写的「暂不引入」是错判,已修**
- **MAC 不校验对我们是活风险**:金库读取链(sops-age)不校验 MAC ⇒ 依赖官方 sops CLI 的写入面维持完整性判据。凡「文件没被改」需要强保证的场合,用官方 CLI 解密后比对,不以 sops-age 解密成功当完整性证据(同 #108 判例族)
- **SSH 私钥自动转换面**:lan-mac 的 ~/.ssh/id_ed25519 可被 sops-age 自动发现并转换解金库——私钥面盘点时把 SSH 私钥计入(已入 [[ai-ccoe/inventory/secrets]])
- Vault 存 age 私钥(粘贴方案)与我们无关:金库私钥仍走本地 keys.txt + SOPS_AGE_KEY_FILE 链,不落 Vault KV
- 可借:粘贴方案中 vault-client-typescript 形的外部组合我们不采用(age 私钥不出本地);SOPS_AGE_KEY_CMD 钩子(按需命令取键)未来可用

## 引用

- README/decrypt.ts/age-key.ts/package.json 源码级验证(2026-12-10)
- issues #1(MAC open)/#15(cloudflare open)/#4(deno fixed)/#5(SOPS_AGE_KEY 默认,fixed)
- ccoe_cli package.json L31 + src/lib/{vault,lan,device,grant}.ts import 实证(2026-12-10)
