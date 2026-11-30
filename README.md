# Aleksandr Kuperman

Security researcher and co-founder of [PostCryptum Research](https://postcryptum.io), Switzerland. I work on applied cryptography, trusted computing and smart contracts: keys that no single person or machine controls, and limits that still hold when the software around them is compromised.

[![postcryptum.io](https://img.shields.io/badge/postcryptum.io-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIxMCIvPjxwYXRoIGQ9Ik0yIDEyaDIwTTEyIDJjMyAzIDQgNi41IDQgMTBzLTEgNy00IDEwTTEyIDJjLTMgMy00IDYuNS00IDEwczEgNyA0IDEwIi8%2BPC9zdmc%2B)](https://postcryptum.io) [![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=Sxl042oAAAAJ) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxyZWN0IHg9IjMiIHk9IjkiIHdpZHRoPSI0IiBoZWlnaHQ9IjEyIi8%2BPGNpcmNsZSBjeD0iNSIgY3k9IjUiIHI9IjIuMiIvPjxwYXRoIGQ9Ik0xMCA5aDMuOHYxLjdjLjYtMSAxLjktMiAzLjktMiAzLjYgMCA0LjMgMi40IDQuMyA1LjRWMjFoLTR2LTZjMC0xLjQgMC0zLjItMi0zLjJzLTIuMyAxLjUtMi4zIDMuMVYyMUgxMHoiLz48L3N2Zz4%3D)](https://www.linkedin.com/in/0xkupermind/) [![X](https://img.shields.io/badge/@kupermind-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/kupermind)

## Now

Projects I work on at PostCryptum Research, all on test networks today:

- **[Agent keys](https://github.com/postcryptum-research/agent-keys)**: wallets for AI agents. The key is generated inside the machine's security chip and never leaves it; the chain enforces the owner's limits on every payment, swap and transfer.
- **[TEE signer](https://github.com/postcryptum-research/tee-signer)**: a self-hosted Bitcoin hot wallet without a hot seed, built first for BTCPay Server. The enclave signs only inside a mandate the owner signed on a separate device.
- **[Confidant](https://github.com/postcryptum-research/confidant)**: confidential payments on the XRP Ledger. Zero-knowledge proofs keep senders, receivers and amounts off the public ledger, while a holder can still open their own activity to an auditor with a viewing key.
- **[TRUST](https://postcryptum.io/trust)**: settlement logic for chains without smart contracts. A threshold of machines, each with a hardware enclave, checks every transaction against the owner's rules before signing, and even a code upgrade needs their consensus.

## Before

- **Olas protocol (2021–2026):** main author of the on-chain core, in production since 2022: [governance](https://github.com/valory-xyz/autonolas-governance), [tokenomics](https://github.com/valory-xyz/autonolas-tokenomics) and [registries](https://github.com/valory-xyz/autonolas-registries), plus the Solana [lockbox](https://github.com/valory-xyz/lockbox-solana).
- **[stOLAS](https://lstolas.xyz):** a cross-chain ERC-4626 liquid-staking vault for OLAS that I designed, live since October 2025.
- **Hackathons:** first place at three Ethereum hackathons, 2023–2025: [Goldman Stacked](https://ethglobal.com/showcase/goldman-stacked-xr505), [Collateralisation](https://ethglobal.com/showcase/collateralisation-st-y64hz), [Plantation Station](https://devfolio.co/projects/plantation-station-0db8).
- **Before crypto:** R&D at Huawei Ireland Research Center (RDMA and just-in-time query compilation for a distributed SQL engine), and high-performance computing at EPFL's Blue Brain Project (the NEURON simulator at the scale of 200 million neurons on 3 million threads).

## Security

- Sponsor side of three Code4rena contests; auditor on Code4rena and Immunefi.
- About 80 recorded internal review rounds across the Olas contracts, each with written findings, a proof of concept and a check of the fix.

## Publications and Talks

### Talks

<a href="https://www.youtube.com/watch?v=XL_Nn4oep6M&t=15430s"><img src="https://img.youtube.com/vi/XL_Nn4oep6M/maxresdefault.jpg" width="480" alt="Bringing Visibility to Agents, Trustless Agent Day, Devconnect Buenos Aires"></a>

- *Bringing Visibility to Agents*. Trustless Agent Day, Devconnect, Buenos Aires, 2025 ([recording](https://www.youtube.com/watch?v=XL_Nn4oep6M&t=15430s), from 4:17:10).
- *Simulating Morphologically Detailed Neuronal Networks at Extreme Scale*. ParCo 2015, Edinburgh.
- *Parallel Hybrid Mesh Adaptation*. SIAM Conference on Computational Science and Engineering, Reno, 2011.
- *Reliable, Automated & Adaptive Simulations at Large-Scale* (short course). 19th International Meshing Roundtable, Chattanooga, 2010.
- *Subdomain Communication to Increase Scalability in Large-Scale Scientific Applications*. ACM International Conference on Supercomputing, Yorktown Heights, 2009.
- Co-author: *Adaptive Computational Fluid Dynamics: Petascale and Beyond*, SciDAC 2010, Chattanooga; *Petascale Adaptive Computational Fluid Dynamics*, CScADS workshop, Snowbird, 2010.

### Publications

PhD in computer science, Rensselaer Polytechnic Institute (2012). Papers published as **Aleksandr Ovcharenko**; selected:

- *Reconstruction and Simulation of Neocortical Microcircuitry*. Cell, 2015.
- *CoreNEURON: An Optimized Compute Engine for the NEURON Simulator*. Frontiers in Neuroinformatics, 2019 ([code](https://github.com/BlueBrain/CoreNeuron)).
- *Neighborhood communication paradigm to increase scalability in large-scale dynamic scientific applications*. Parallel Computing, 2012.

All papers: [Google Scholar](https://scholar.google.com/citations?user=Sxl042oAAAAJ).

## Contact

Open to research collaborations and security reviews: [LinkedIn](https://www.linkedin.com/in/0xkupermind/).
