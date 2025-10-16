
JobChain is a decentralized autonomous organization (DAO) that facilitates verified employer-worker matching on the Stacks blockchain. The system enables transparent job posting, application processing, and reputation management through smart contracts.

## 🚀 Features

### Core Functionality
- **Job Posting**: Employers can create detailed job listings with payment terms
- **Application System**: Workers can apply to jobs with required information
- **Verification Process**: Multi-step verification for both employers and workers
- **Payment Escrow**: Secure payment holding and release mechanism
- **Reputation Tracking**: Comprehensive rating system for all participants
- **Dispute Resolution**: Decentralized dispute handling for job conflicts

### Security Features
- **Identity Verification**: On-chain verification status tracking
- **Escrow Protection**: Automated payment release based on job completion
- **Anti-Spam**: Application limits and reputation requirements
- **Transparent Ratings**: Public reputation scores for trust building

## 📋 System Architecture

The JobChain DAO consists of two main smart contracts:

### 1. Job DAO Contract (`job-dao.clar`)
- Handles job lifecycle management
- Manages applications and worker selection
- Controls payment escrow and release
- Tracks job completion status

### 2. Reputation System Contract (`reputation-system.clar`)
- Maintains employer and worker reputation scores
- Records completion history and ratings
- Provides verification status tracking
- Handles reputation-based access control

## 🔧 Technical Implementation

### Job States
1. **Open**: Accepting applications
2. **In Progress**: Worker assigned, work ongoing
3. **Completed**: Work finished, payment released
4. **Disputed**: Conflict resolution in progress
5. **Cancelled**: Job cancelled by employer

### Payment Flow
1. Employer posts job with escrow deposit
2. Worker selected and job begins
3. Work completed and verified
4. Payment automatically released to worker
5. Reputation updated for both parties

### Reputation Scoring
- **Base Score**: Starting at 100 points
- **Completion Bonus**: +10 points per completed job
- **Quality Rating**: 1-5 star system affects score
- **Dispute Penalty**: -20 points for disputed jobs
- **Verification Bonus**: +50 points for verified accounts

## 📊 Data Structures

### Job Structure
```clarity
{
  job-id: uint,
  employer: principal,
  title: (string-ascii 100),
  description: (string-ascii 500),
  payment-amount: uint,
  deadline: uint,
  status: (string-ascii 20),
  selected-worker: (optional principal),
  completion-time: (optional uint)
}
```

### Application Structure
```clarity
{
  application-id: uint,
  job-id: uint,
  applicant: principal,
  proposal: (string-ascii 300),
  bid-amount: uint,
  application-time: uint
}
```

### Reputation Structure
```clarity
{
  user: principal,
  score: uint,
  completed-jobs: uint,
  average-rating: uint,
  is-verified: bool,
  total-earned: uint
}
```

## 🎯 Usage Examples

### For Employers
1. **Post a Job**: Create job listing with payment amount
2. **Review Applications**: Browse worker proposals and bids
3. **Select Worker**: Choose best candidate and start job
4. **Verify Completion**: Confirm work is satisfactory
5. **Rate Worker**: Provide feedback and rating

### For Workers
1. **Browse Jobs**: View available opportunities
2. **Submit Application**: Apply with proposal and bid
3. **Complete Work**: Deliver according to requirements
4. **Receive Payment**: Automatic release upon verification
5. **Build Reputation**: Accumulate positive ratings

## ⚙️ Setup and Deployment

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for testing
- Node.js for testing framework

### Installation
```bash
# Clone the repository
git clone <repository-url>
cd JobChain

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Configuration
The project includes configuration files for different networks:
- `settings/Devnet.toml`: Local development
- `settings/Testnet.toml`: Stacks testnet
- `settings/Mainnet.toml`: Production deployment

## 🧪 Testing

The project includes comprehensive test coverage:
- Unit tests for all contract functions
- Integration tests for complete workflows
- Edge case testing for security scenarios
- Performance tests for scalability

Run tests with:
```bash
clarinet test
```

## 🔐 Security Considerations

### Access Control
- Only employers can post jobs
- Only registered workers can apply
- Payment release requires verification
- Reputation updates are automated

### Economic Security
- Minimum escrow requirements
- Application fees to prevent spam
- Reputation thresholds for high-value jobs
- Dispute resolution mechanisms

## 📈 Future Enhancements

- Multi-signature employer accounts
- Skill-based job matching algorithms
- Integration with external identity providers
- Mobile app for easier access
- DAO governance for system parameters

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines and submit pull requests for any improvements.

## 📞 Support

For support and questions, please open an issue in the GitHub repository or contact the development team.

---

*JobChain DAO - Revolutionizing decentralized work through blockchain technology* 🚀