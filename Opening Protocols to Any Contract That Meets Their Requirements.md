# Opening Protocols to Any Contract That Meets Their Requirements (Formal Verification and Succinct Proofs)

![image](images/many_contracts_one_open_framework.png)

Ethereum smart contracts have limited ways to verify the behavior of other contracts. They can inspect bytecode, query interfaces, and call functions, but these checks alone do not generally establish how another contract will behave across all relevant inputs and states.

Combining **formal verification** with **succinct cryptographic proofs** could make stronger guarantees available onchain. The formal verification would happen offchain, while a compact proof would allow other contracts to check the result efficiently.

## How it could work

A possible implementation would combine three components:

1. **Specify and prove the behavior with [EquiVM](https://github.com/argotorg/EquiVM) and Lean.**  
   Describe the contract’s behavior using EquiVM’s Stele specification language and prove that its EVM bytecode implements that specification. Then prove that the specification satisfies the required behavioral properties. Together, these proofs establish that the exact bytecode meets the requirements under explicitly stated assumptions.

2. **Generate a compact cryptographic proof using an approach such as [zkPi](https://eprint.iacr.org/2024/267.pdf).**  
   zkPi provides a possible building block for proving that a Lean theorem has a valid proof. This would let an onchain verifier check a small cryptographic certificate without processing the full formal proof. The useful features here are compactness and efficient verification; the underlying formal proof can remain public.

3. **Verify and use the guarantee on Ethereum.**  
   A verifier contract checks the cryptographic proof and confirms that it applies to the required specification and the target contract’s deployed bytecode. A protocol can then make this verification a condition for accepting that contract.

Connecting these components would require additional engineering. Any relevant assumptions about contract state, upgrades, or external dependencies must also be proved or checked onchain, so that the guarantee applies when the protocol relies on it.

## What this enables

This could enable **permissionless integration of tokens and other contracts**. A protocol could publish the properties it requires, and anyone could submit a proof that a candidate contract satisfies them. The contract’s other behavior can remain unrestricted, provided it satisfies the narrow requirements the protocol relies on.

For example, a protocol that requires token transfers to deliver the exact requested amount could admit tokens whose transfers are proved to charge no fees. Its admission rules could check that guarantee directly, without relying on a trusted party to certify each token’s behavior.

Other integration requirements could be handled similarly: a function must return a specified result, a frozen record must remain unchanged, or an implementation must have no upgrade mechanism. Protocols could use these guarantees to support a broader range of contracts while enforcing the specific behavior they depend on.
