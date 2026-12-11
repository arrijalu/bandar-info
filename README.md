# BandarGame — information site

The public information site for BandarGame, a confidential market-manipulation
game built for the Zama Developer Program Season 5 (Confidential Gaming).
Problem, solution, how it plays, positioning, what's live, background, and
honest limits.

- Play the demo: https://arrijalu.github.io/bandar-demo-gpt/
- Chain: Ethereum Sepolia (testnet) · Zama FHEVM
- Real historical daily stock closes (sealed ticker/period, revealed at
  mirror), mock balance, no real money, not investment. Reward slots are
  unfunded · no payout, stated on the site. 8 rounds, pool ranked (S13) + ranked (S11) + liquidation (S12) +
  practice (30s, rotates via registry 0xB402815CFB4cFBde80541f03Ad01FE00E879717b,
  current 9002 0x4F83744F7eE196E31B975dE3a0df5018515bEA63), 95% settlement
  mark (5% anti-hoarding haircut), sells at 102%.

Design reference (per workspace design discipline): "Game Skin Web Design"
(Figma Community) primary, "Fincoin X" secondary — logged in getdesign.md.

- Contracts + tests: https://github.com/arrijalu/be-a-whale
  (63 passing, 1 pending, 0 failing; security spec 12/0; GitHub Actions
  CI on every push). All five live contracts Etherscan + Sourcify verified.
