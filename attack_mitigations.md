# Detailed Information on how the mitigations are applied

## Mitigations Injection-free attack
1. Not in radio range of attacker $\rightarrow$ implementation of the methods `cmd_advertise()``, advertise_start()` and `advertise_stop()` and the command `bleframework advertise <start | stop>`, respectively. As soon as the device is connected to another device, advertising stops. When the devices disconnect, advertisement does NOT start automatically again. When not advertising, the device is non-discoverable and non-connectable. The Kconfig flag `BT_LIM_ADV_TIMEOUT` can further restrict discoverability and connectability (default 30s).
2. Delete-the-first-LTK strategy $\rightarrow$ Kconfig flag `CONFIG_BT_KEYS_OVERWRITE_OLDEST`, for more accuracy additionally `CONFIG_BT_KEYS_SAVE_AGING_COUNTER_ON_PAIRING`
3. User-selected deletion of devices → implementation of the method `cmd_pairing_delete()` and command `bleframework unpair <BDA (public | random) | all>` 
4. Whitelisting $\rightarrow$ Kconfig flag `BT_FILTER_ACCEPT_LIST`
5. Ignoring renegotiation request $\rightarrow$ 
6. Pseudo-random deletion tactic of LTK $\rightarrow$ implementation of the Kconfig flag `CONFIG_BT_KEYS_OVERWRITE_RANDOM`


## Mitigations Secure Connections Downgrade attack
1. Forcing Secure Connections $\rightarrow$ Kconfig flag `BT_SMP_SC_PAIR_ONLY` (default, all Security Mode 1 levels can be used)
2. Forcing Secure Connections Only Mode $\rightarrow$ Kconfig flag `BT_SMP_SC_ONLY` (use of Security Mode 1 Level 4 only with exception for services that only require Security Mode 1 Level 1 (no security))


## Mitigations KNOB attack
1. Set minimum and maximum encryption key size to 16 $\rightarrow$ Kconfig flag `BT_SMP_MIN_ENC_KEY_SIZE` (defult 16) 
2. Forcing Secure Connections Only Mode $\rightarrow$ Kconfig flag `BT_SMP_SC_ONLY` (use of Security Mode 1 Level 4 only with exception for services that only require Security Mode 1 Level 1 (no security))


## Mitigations Nino attack