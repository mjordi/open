# AGENTS.md - AI Assistant Instructions

This file provides context and instructions to help AI coding agents work on the OPEN project.

## Context7 Integration

Use the Context7 MCP tools to look up current documentation for the libraries this project depends on (Hardhat 3, ethers v6, Vitest, Solidity) before writing setup, configuration, or API-dependent code whose current API you are unsure of.

## Project Overview

OPEN is a blockchain-based access management system implementing role-based access control for digital assets using Ethereum smart contracts.

### Technology Stack
- **Smart Contracts**: Solidity ^0.8.20
- **Development Framework**: Hardhat
- **Blockchain Interaction**: ethers.js v6 (frontend loads it from a CDN; tests use `@nomicfoundation/hardhat-ethers`)
- **Frontend**: Vanilla JavaScript (no framework)
- **Node Version**: >=24.0.0

## Build and Setup

### Initial Setup
```bash
# Install dependencies
npm install

# Compile smart contracts
npx hardhat compile

# Generate frontend artifacts from compiled contracts
npm run generate

# Build frontend
npm run build
```

### Development Commands
```bash
# Start local Hardhat node
npx hardhat node

# Deploy contracts: use the Deploy form in the frontend (`deployContract` in frontend/src/js/app.js)

# Run all tests (contract + frontend)
npm run test:all

# Clean build artifacts
npx hardhat clean
```

## Testing Protocol

Verify changes to smart contracts or core functionality with the full test suite before reporting a task complete.

### Required Testing Steps
1. Run the full suite: `npm run test:all` (contract tests plus frontend tests)
2. Confirm every contract and frontend test passes
3. Update tests when adding new functionality
4. Add tests for any new input validation

### Test Organization
- `test/AccessManagement.test.js` - access control contract (Hardhat + Mocha)
- `test/AssetTracker.test.js` - asset tracking
- `test/RoleBasedAcl.test.js` - role-based ACL
- `test/frontend/*.test.js` - Vitest tests for the frontend modules

## Code Conventions

### Smart Contract Guidelines
- Use explicit visibility modifiers (public, external, internal, private)
- Include NatSpec comments for all functions (@notice, @dev, @param, @return)
- Validate all inputs (non-empty strings, non-zero addresses)
- Emit events for all state changes
- Use meaningful variable names (no single letters except loop counters)

### Frontend Guidelines
- Use ES6 modules (import/export)
- Avoid jQuery or heavy frameworks - use vanilla JavaScript
- Store blockchain data in localStorage when appropriate
- Handle MetaMask connection errors gracefully
- Provide user feedback for all blockchain transactions

### File Structure
```
/contracts          - Solidity smart contracts
/scripts            - Build, artifact-generation and solc-cache scripts
/test               - Hardhat test files
/frontend           - Frontend application
  /public           - index.html and static assets
  /src
    /js             - JavaScript modules (app.js, network-config.js, ...)
    /css            - Stylesheets
    /generated      - Contract ABI and bytecode (generated, committed)
  /dist             - Build output (gitignored)
/docs               - Project documentation
```

## Development Environment Tips

### Contract Development
- Hardhat `artifacts/` is gitignored; `frontend/src/generated/abi.js` and `bytecode.js` are committed - run `npm run generate` after any contract change so they match
- Use `npx hardhat compile --force` to force recompilation
- Frontend artifacts are auto-generated from contract ABIs
- Local blockchain starts at http://localhost:8545

### Frontend Development
- `frontend/public/index.html` loads scripts from `../src/`; run `npm run build` and serve `frontend/dist` (e.g. `npx http-server frontend/dist -p 8000`) for local testing
- MetaMask should connect to localhost:8545 for local development
- Contract addresses are shown in the app after deploying from the Deploy form
- Check browser console for wallet/provider connection issues

### Common Issues
- **Artifacts missing**: Run `npm run generate`
- **Tests failing**: Ensure you're using Node >= 24.0.0
- **MetaMask not connecting**: Check network is localhost:8545, Chain ID 31337
- **Contract not found**: Redeploy contracts after restarting Hardhat node

## Deployment and Security

### Vercel Deployment
- Contracts directory must NOT be in .vercelignore (needed for compilation)
- Scripts directory must NOT be in .vercelignore (needed for artifact generation)
- Build command: `npm run build` (compiles contracts and generates artifacts)
- Output directory: `frontend/dist`
- Install command: `npm install`
- Framework preset: Other (no framework)
- Dev command: `npm run serve` (local development only, NOT for deployment)
- All settings are defined in `vercel.json` and should match Project Settings
- Production deployments use the settings from `vercel.json`; do not add overrides in Project Settings

### Security Considerations
- **Private Keys**: Never commit .env files or private keys
- **Input Validation**: All contract functions validate inputs
- **Access Control**: Owner/admin checks on all privileged functions
- **Gas Optimization**: Use batch operations for multiple authorizations
- **Immutability**: Contracts cannot be upgraded after deployment

### Environment Variables
No script or `hardhat.config.js` currently reads environment variables. If you add a network that needs keys, keep them in `.env` (gitignored) and never commit it.

## Documentation Requirements

A task is complete only when the documentation it affects is updated.

### Files to Update
- `README.md` - Installation, usage, features, configuration
- `docs/DEVELOPMENT.md` - Development setup, build process, dependencies
- `docs/ROLES.md` - Smart contract roles and permissions
- `docs/TESTING.md` - Test procedures and coverage
- `docs/IMPROVEMENTS.md` - Known issues and future enhancements

### Documentation Checklist
- [ ] Update version numbers if applicable
- [ ] Add/update code examples
- [ ] Update configuration examples
- [ ] Verify cross-references between docs
- [ ] Check for outdated information
- [ ] Update table of contents if needed

## Key Project Conventions

### Contract Naming
- Main contract: `AccessManagement` in `contracts/aaas.sol`
- Asset tracking: `AssetTracker` in `contracts/AssetTracker.sol`
- Role-based ACL: `RoleBasedAcl` in `contracts/RoleBasedAcl.sol`

### Role Types
- `"admin"` - Can manage access control
- `"permanent"` - Permanent access without expiration
- `"temporary"` - Time-limited access with duration parameter

### Event Naming
- All events use PascalCase
- Critical events: AssetCreate, AuthorizationCreate, AuthorizationRemove, AccessLog, OwnershipTransferred

### Gas Optimization
- Use batch operations when possible (`addAuthorizationBatch`, `removeAuthorizationBatch`)
- Batch operations save gas vs. multiple individual calls

## Critical Paths and Workflows

### Adding New Contract Function
1. Add function to contract with NatSpec comments
2. Add input validation
3. Emit appropriate event
4. Write comprehensive tests
5. Run full test suite
6. Update docs/ROLES.md with new capability
7. Regenerate frontend artifacts if ABI changes

### Fixing Contract Bug
1. Write failing test that demonstrates the bug
2. Fix the contract code
3. Verify test now passes
4. Run full test suite
5. Update documentation
6. Commit with descriptive message

### Frontend Changes
1. Make changes to frontend JavaScript/HTML/CSS
2. Test in browser with local Hardhat node
3. Test MetaMask integration
4. Test on different networks if applicable
5. Update README.md if user-facing changes
6. Test Vercel build locally if possible

## Quick Reference

### Essential Commands
```bash
npm install              # Install dependencies
npx hardhat compile      # Compile contracts
npm run generate         # Generate frontend artifacts
npm run build            # Full build (compile + generate + frontend)
npm run test:all         # Run all tests (contract + frontend)
npx hardhat node         # Start local blockchain
```

### Important File Paths
- Contract artifacts: `artifacts/contracts/aaas.sol/AccessManagement.json`
- Frontend artifacts: `frontend/src/generated/abi.js`, `frontend/src/generated/bytecode.js`
- Test files: `test/*.test.js`
- Artifact generation: `scripts/generate-frontend-artifacts.js`

### Network Configuration
- Local: http://localhost:8545 (Chain ID: 31337)
- No other networks are configured; add them to `hardhat.config.js` as needed (e.g. Sepolia)
