# BUIDL Details — paste these two lines at the TOP of the Details field
# (update the mainnet link after mainnet deploy; testnet link is live now)

Mainnet deployment link: [PENDING — deploying to gnoland-1; testnet link below is live]
Mainnet realm or package path: gno.land/r/g1ye3g80l6h3xzhh0jsn3d7als50anehzt83y9yr/agentvault

Testnet deployment link: https://gnoweb.onyx.testnets.gno.land/r/g1ye3g80l6h3xzhh0jsn3d7als50anehzt83y9yr/agentvault
Public repo: https://github.com/freshcanibowl/agentvault
Landing page: https://agentvault-tpxv.onrender.com

---

# On-chain demo evidence (onyx-1 testnet, already executed)

| Step | Function | Result | Tx Hash (base64) | Height |
| :--- | :--- | :--- | :--- | :--- |
| Deploy | addpkg | Realm published | byhEPHVWiGZC39zLJ1tmihObKETPRX06QPQQ/47qaMw= | 1925312 |
| Fund | Deposit (100 GNOT) | OK | p6VwGlHfO+mAUWnpWwDWoVKCH8AsY4v8yFyrd39zAhI= | 1925332 |
| Policy | Configure (5 GNOT/tx, 20 GNOT daily) | OK | m9tiPNiyEzsuZhjoREkzBxrpLCF7Y0g3duHbVUhRpJQ= | 1925338 |
| Valid spend | Spend 2 GNOT "api-credits-task-1" | OK | JNvjQ5OSSp0J985CgMcHYWY43fnrvxoQ9d4/SruxsQM= | 1925383 |
| Over-cap | Spend 6 GNOT (> 5 GNOT maxPerTx) | ABORTED: capguard: paused or exceeds maxPerTx | (rejected on-chain) | — |
| Kill switch | SetPaused(true) | OK | DzS2jQw9zW+JIH5SXeUUmIMigX9rY4CWAgH9PHVaJx4= | — |
| Blocked spend | Spend while paused | ABORTED: capguard: paused or exceeds maxPerTx | (rejected on-chain) | — |
| Resume | SetPaused(false) | OK | e8OFnpNGRRDqqhIGWvaXvNlRwPsz/zAfo/Mmd3ti+fU= | — |

Final on-chain Render state:
- Vault: g17scwq2u69wgkm40aaqr7cyst8sv7zehlg0m87s (98,000,000 ugnot)
- Agent: ACTIVE, Max/Tx: 5,000,000 ugnot, Token Bucket: 18,000,000 / 20,000,000

---

# Demo video script (~90 seconds)

1. **(0:00–0:10) Hook.** Screen: gnoweb dashboard of AgentVault. "AI agents hold wallets. If one gets prompt-injected, it can drain your funds. AgentVault puts the cap on-chain."
2. **(0:10–0:25) The contract.** Show agentvault.gno (~120 lines). Point at the token bucket: "Daily budget refills linearly by the second — no midnight boundary exploit, constant gas. Two integers enforce the whole policy."
3. **(0:25–0:40) Tests.** Run `gno test -v .` — all pass. "Authorization, per-tx caps, bucket drain, linear refill, kill switch — covered."
4. **(0:40–1:05) Live on-chain evidence.** On gnoscan/gnoweb show the tx table above: Deposit → Configure → Spend OK → over-cap REJECTED on-chain → SetPaused → spend REJECTED while paused → resume. Refresh gnoweb: bucket 18/20, ACTIVE.
5. **(1:05–1:20) Dashboard + landing.** Show https://gnoweb.onyx.testnets.gno.land/r/g1ye3g80l6h3xzhh0jsn3d7als50anehzt83y9yr/agentvault and https://agentvault-tpxv.onrender.com.
6. **(1:20–1:30) Close.** "The agent can never touch its own policy. Worst-case loss is one bucket. AgentVault — ship agents, not risk."

# Submission checklist

- [x] Testnet link live on onyx-1
- [ ] Mainnet link + package path at the top of BUIDL Details (mainnet deploy pending GNOT)
- [x] Public GitHub repository
- [x] Genuine Gno component (realm deployed on-chain)
- [x] README (README.md)
- [ ] Demo video (record per script above; on-chain evidence table provides every shot)
- [x] Short description (short-description.txt)
