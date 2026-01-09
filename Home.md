Welcome to the nosoR wiki!

The initial work will be done on the nosoR-dev branch.

This will get to a stage that can bootstrap testnet.
Initial validation work is likely to be done via a regtest network

Tasks:

* Implement KawPOW as PoW
* P2P: 20666 (21666 for Testnet) 22666 for regtest
* RPC: 20667 (21667 for Testnet) 22667 for regtest
* Premine 9M and allocate
* Seed from seed.nosor.crypto / testnet.nosor.crypto
* 50% PoS / 40% PoW / 10% DevFee (DF - 1% to Foztor, 9% to multi-sig wallet)
* Max supply 21,000,000 NOSOR 
* Initial block reward: 12 NOSOR
* Halving schedule: Halving every 630,720 blocks (~3 years) - actual 50% reduction in emission

NB - we will not use the platform MN_RR feature (at least at launch as it complicates things):
 consensus.MN_RRHeight = 999999999; // MN_RR NOT USED ON NOSOR


