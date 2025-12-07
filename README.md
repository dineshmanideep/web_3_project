# Cryptocurrency Transaction & Transfer Application

## 🌟 Overview

This is a decentralized Web 3.0 application that enables users to send Ethereum cryptocurrency across the world through a modern, intuitive interface. Built with cutting-edge blockchain technology, this application demonstrates the power of decentralized finance (DeFi) by allowing peer-to-peer cryptocurrency transactions without intermediaries.

The platform leverages Ethereum blockchain, smart contracts written in Solidity, and MetaMask wallet integration to provide a secure, transparent, and efficient way to transfer crypto assets globally.

## ✨ Key Features

- **🔐 Wallet Integration**: Seamless connection with MetaMask wallet for secure authentication
- **💸 Ethereum Transactions**: Send ETH to any Ethereum address globally
- **📝 Transaction Messages**: Attach personalized messages and keywords to your transactions
- **🎨 GIF Integration**: Each transaction displays a unique GIF based on the keyword provided
- **📊 Transaction History**: View all your past transactions with complete details
- **🔍 Blockchain Explorer**: Direct links to Etherscan for transaction verification
- **⚡ Real-time Updates**: Automatic refresh of transaction status and wallet balance
- **🎯 Responsive Design**: Beautiful, mobile-friendly interface built with Tailwind CSS
- **🛡️ Security Guaranteed**: Decentralized architecture ensures privacy and security

## 🏗️ Architecture

### Frontend (Client)
- **Framework**: React  with Vite build tool
- **Styling**: Tailwind CSS for modern, responsive UI
- **Animations**: Framer Motion for smooth transitions
- **Blockchain Integration**: Ethers.js  for Ethereum interaction
- **Icons**: React Icons library

### Smart Contract (Blockchain)
- **Language**: Solidity 
- **Development Environment**: Hardhat
- **Network**: Ethereum (Ropsten testnet)

### Smart Contract Features
The `Transactions.sol` contract includes:
- Transaction storage and retrieval
- Event emission for transaction tracking
- Transaction counter functionality
- Structured data for sender, receiver, amount, message, timestamp, and keyword

## 📂 Project Structure

```
project_web3.0/
├── client/                      # Frontend React application
│   ├── src/
│   │   ├── components/         # React components
│   │   │   ├── Welcome.jsx     # Main transaction interface
│   │   │   ├── Transactions.jsx # Transaction history display
│   │   │   ├── Services.jsx    # Services showcase
│   │   │   ├── Navbar.jsx      # Navigation bar
│   │   │   ├── Footer.jsx      # Footer component
│   │   │   └── Loader.jsx      # Loading animation
│   │   ├── context/
│   │   │   └── TransactionContext.jsx  # Global state management
│   │   ├── hooks/
│   │   │   └── useFetch.jsx    # GIF fetching hook
│   │   ├── utils/
│   │   │   ├── constants.js    # Contract ABI and address
│   │   │   ├── shortenAddress.js # Address formatting utility
│   │   │   └── dummyData.js    # Sample transaction data
│   │   ├── App.jsx             # Main application component
│   │   └── main.jsx            # Application entry point
│   └── package.json
│
└── smart_contract/             # Blockchain smart contract
    ├── contracts/
    │   └── Transactions.sol    # Main transaction contract
    ├── scripts/
    │   └── deploy.js           # Deployment script
    └── hardhat.config.js       # Hardhat configuration
```

## 🛠️ Technologies Used

### Frontend
- **React** - UI library
- **Vite** - Fast build tool and dev server
- **Ethers.js** - Ethereum wallet implementation
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **React Icons** - Icon components

### Blockchain
- **Solidity** - Smart contract programming language
- **Hardhat** - Ethereum development environment
- **Ethers.js** - Ethereum library
- **Waffle** - Smart contract testing

### Tools
- **MetaMask** - Ethereum wallet browser extension
- **Alchemy** - Blockchain development platform
- **Etherscan** - Ethereum blockchain explorer

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MetaMask browser extension
- Ethereum account with test ETH (for testnet)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd project_web3.0
   ```

2. **Install client dependencies**
   ```bash
   cd client
   npm install
   ```

3. **Install smart contract dependencies**
   ```bash
   cd ../smart_contract
   npm install
   ```

### Smart Contract Deployment

1. **Configure Hardhat**
   - Update `hardhat.config.js` with your Alchemy API URL and private key
   - Ensure you're using a testnet (Ropsten, Goerli, or Sepolia)

2. **Deploy the contract**
   ```bash
   cd smart_contract
   npx hardhat run scripts/deploy.js --network ropsten
   ```

3. **Update contract address**
   - Copy the deployed contract address
   - Update `client/src/utils/constants.js` with the new address

### Running the Application

1. **Start the development server**
   ```bash
   cd client
   npm run dev
   ```

2. **Open your browser**
   - Navigate to `http://localhost:3000`
   - Connect your MetaMask wallet
   - Ensure you're on the correct network (Ropsten)

## 💡 How It Works

1. **Connect Wallet**: Users connect their MetaMask wallet to authenticate
2. **Fill Transaction Form**: Enter recipient address, amount, keyword, and message
3. **Send Transaction**: Submit the transaction which:
   - Sends ETH through MetaMask
   - Records transaction data on the blockchain via smart contract
   - Emits an event for transaction tracking
4. **View History**: All transactions are displayed with associated GIFs and details
5. **Verify on Blockchain**: Click any transaction to view it on Etherscan

## 🔑 Core Functionality

### TransactionContext
The application uses React Context API to manage global state:
- Wallet connection status
- Current account address
- Transaction form data
- Transaction history
- Loading states

### Smart Contract Methods
- `addToBlockchain()`: Records new transactions
- `getAllTransactions()`: Retrieves transaction history
- `getTransactionCount()`: Returns total number of transactions

## 🔒 Security Features

- Decentralized architecture - no central server
- MetaMask signature verification for all transactions
- Smart contract immutability on blockchain
- Client-side encryption of sensitive data
- Direct wallet-to-wallet transfers


## 🌐 Network Configuration

Currently configured for Ethereum Ropsten testnet. Can be modified in `hardhat.config.js` for:
- Mainnet deployment
- Other testnets (Goerli, Sepolia)
- Layer 2 solutions (Polygon, Arbitrum)

## 📝 Environment Variables

Create a `.env` file in the smart_contract directory:
```
ALCHEMY_API_KEY=your_alchemy_api_key
PRIVATE_KEY=your_wallet_private_key
```


