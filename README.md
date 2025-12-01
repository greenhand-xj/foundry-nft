# Foundry NFT 项目

这是一个使用 Foundry 框架开发的 NFT（非同质化代币）智能合约项目，包含两种不同类型的 NFT 实现：BasicNft 和 MoodNft。

## 📋 项目简介

本项目演示了两种不同的 NFT 实现方式：

1. **BasicNft** - 基础的 ERC721 NFT 合约，支持铸造带有自定义 tokenURI 的 NFT
2. **MoodNft** - 动态 NFT 合约，NFT 的状态可以在 HAPPY（快乐）和 SAD（悲伤）之间切换，并且元数据完全存储在链上

## ✨ 特性

- 🎨 基于 OpenZeppelin 的 ERC721 标准实现
- 🔄 动态 NFT - MoodNft 支持状态切换
- 📦 完全链上的 NFT 元数据（MoodNft）
- 🧪 完整的测试覆盖
- 🚀 自动化部署脚本
- 🔧 便捷的 Makefile 命令

## 📦 技术栈

- **Foundry** - 智能合约开发框架
- **Solidity ^0.8.19** - 智能合约编程语言
- **OpenZeppelin Contracts v5.0.2** - 安全的智能合约库
- **Foundry DevOps** - 部署和交互工具

## 🛠️ 安装

### 前置要求

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- Git

### 克隆仓库并安装依赖

```bash
git clone <your-repo-url>
cd foundry-nft
make install
```

或者手动安装：

```bash
forge install cyfrin/foundry-devops@0.2.2 --no-commit
forge install foundry-rs/forge-std@v1.8.2 --no-commit
forge install openzeppelin/openzeppelin-contracts@v5.0.2 --no-commit
```

### 构建项目

```bash
make build
```

## 📝 合约说明

### BasicNft

一个简单的 ERC721 NFT 合约实现。

**主要功能：**
- `mintNft(string memory _tokenURI)` - 铸造新的 NFT，并设置其 tokenURI
- `tokenURI(uint256 tokenId)` - 获取指定 NFT 的 URI

**特点：**
- NFT 名称: "Dogie"
- NFT 符号: "DOG"
- 支持自定义 tokenURI（可以是 IPFS 链接或其他 URI）

### MoodNft

一个动态的 ERC721 NFT 合约，NFT 的外观会根据心情状态改变。

**主要功能：**
- `mintNft()` - 铸造新的 MoodNft（默认为 HAPPY 状态）
- `flipMood(uint256 tokenId)` - 切换指定 NFT 的心情状态
- `tokenURI(uint256 tokenId)` - 动态生成完全链上的元数据

**特点：**
- NFT 名称: "Mood NFT"
- NFT 符号: "MN"
- 两种状态：HAPPY（快乐）和 SAD（悲伤）
- 使用 SVG 格式的图像，完全存储在链上
- 元数据使用 Base64 编码，符合 ERC721 标准
- 只有 NFT 的所有者或被授权地址可以切换心情

## 🚀 使用方法

### 配置环境变量

创建 `.env` 文件并添加以下变量：

```bash
SEPOLIA_RPC_URL=<your-sepolia-rpc-url>
PRIVATE_KEY=<your-private-key>
ETHERSCAN_API_KEY=<your-etherscan-api-key>
```

### 运行测试

```bash
make test
```

### 启动本地 Anvil 节点

```bash
make anvil
```

### 部署合约

#### 部署到本地网络（Anvil）

**部署 BasicNft：**
```bash
make deploy
```

**部署 MoodNft：**
```bash
make deployMood
```

#### 部署到 Sepolia 测试网

**部署 BasicNft：**
```bash
make deploy ARGS="--network sepolia"
```

**部署 MoodNft：**
```bash
make deployMood ARGS="--network sepolia"
```

### 与合约交互

#### BasicNft 交互

**铸造 BasicNft：**
```bash
make mint
```

在 Sepolia 上铸造：
```bash
make mint ARGS="--network sepolia"
```

#### MoodNft 交互

**铸造 MoodNft：**
```bash
make mintMoodNft
```

**切换心情状态：**
```bash
make flipMoodNft
```

在 Sepolia 上操作：
```bash
make mintMoodNft ARGS="--network sepolia"
make flipMoodNft ARGS="--network sepolia"
```

## 📁 项目结构

```
foundry-nft/
├── src/                      # 智能合约源代码
│   ├── BasicNft.sol         # 基础 NFT 合约
│   └── MoodNft.sol          # 动态心情 NFT 合约
├── script/                   # 部署和交互脚本
│   ├── DeployBasicNft.s.sol
│   ├── DeployMoodNft.s.sol
│   └── Interactions.s.sol
├── test/                     # 测试文件
│   ├── BasicNftTest.t.sol
│   └── MoodNftTest.t.sol
├── images/                   # NFT 图像资源
│   ├── dogNft/
│   └── dynamicNft/          # MoodNft 的 SVG 图像
├── lib/                      # 依赖库
├── foundry.toml             # Foundry 配置文件
├── Makefile                 # 便捷命令
└── README.md
```

## 🧪 测试

运行所有测试：
```bash
forge test
```

运行详细测试（带日志）：
```bash
forge test -vvv
```

生成测试覆盖率报告：
```bash
forge coverage
```

生成 gas 快照：
```bash
make snapshot
```

## 🔧 其他命令

**格式化代码：**
```bash
make format
```

**清理构建文件：**
```bash
make clean
```

**更新依赖：**
```bash
make update
```

## 🌟 MoodNft 工作原理

MoodNft 是一个完全链上的动态 NFT：

1. **SVG 图像**：NFT 的图像以 SVG 格式存储在合约中，有 HAPPY 和 SAD 两种状态
2. **Base64 编码**：元数据在链上动态生成，使用 Base64 编码
3. **状态切换**：NFT 所有者可以随时调用 `flipMood()` 函数切换 NFT 的心情状态
4. **实时更新**：当心情状态改变时，`tokenURI()` 会返回更新后的元数据，NFT 外观即时改变

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📚 学习资源

- [Foundry Book](https://book.getfoundry.sh/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
- [ERC721 Standard](https://eips.ethereum.org/EIPS/eip-721)
- [Cyfrin Updraft](https://updraft.cyfrin.io/)

## ⚠️ 注意事项

- 本项目仅用于学习和演示目的
- 部署到主网前请进行充分的安全审计
- 妥善保管你的私钥，不要泄露给任何人
- 建议先在测试网上进行充分测试

## 🔗 相关链接

- Sepolia Testnet Faucet: https://sepoliafaucet.com/
- Etherscan: https://etherscan.io/
- OpenSea: https://opensea.io/

---

如有问题或建议，欢迎提交 Issue！