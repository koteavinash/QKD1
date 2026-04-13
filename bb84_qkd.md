# Quantum Key Distribution (BB84 Protocol)

Quantum key distribution (QKD) is a method for two parties to establish a shared secret key over a public channel, where any eavesdropping attempt is detectable. The BB84 protocol, proposed by Bennett and Brassard in 1984, is the most well-known QKD protocol.

The protocol leverages a fundamental property of quantum mechanics: **measuring a quantum state disturbs it**. This means any eavesdropper (Eve) who tries to intercept the key will inevitably introduce detectable errors.

---

## Step 1: Alice's Random Bits and Random Bases

Alice starts by generating a random sequence of 0's and 1's. She then randomly selects a **basis** in which to prepare a quantum state, based on each random bit, using the table below (a table that Bob also has):

| Basis | bit = 0 | bit = 1 |
|-------|---------|---------|
| Z     | \|0⟩   | \|1⟩   |
| X     | \|+⟩   | \|−⟩   |

For example, if Alice randomly generated a **0** and randomly selected the **X basis**, then she would prepare the quantum state:

$$|\psi\rangle = |+\rangle_x = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$$

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | ... |
|---|---|---|---|---|---|---|---|---|---|---|
| **Alice's bits** | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | ... |
| **Alice's bases** | X | X | Z | Z | Z | X | Z | Z | X | ... |
| **Alice's states** | \|+⟩ | \|−⟩ | \|0⟩ | \|0⟩ | \|1⟩ | \|−⟩ | \|0⟩ | \|1⟩ | \|+⟩ | ... |

---

## Step 2: Bob's Random Bases

Bob also makes a random choice of bases. Whereas Alice used the basis choice to **prepare** her state, Bob uses his choice to make **measurements**.

- If Bob measures in the **same basis** Alice used for preparation → outcome is **predictable with certainty**.
- If Bob picks a **different basis** → outcome is **random (50/50)**.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | ... |
|---|---|---|---|---|---|---|---|---|---|---|
| **Alice's bits** | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | ... |
| **Alice's bases** | X | X | Z | Z | Z | X | Z | Z | X | ... |
| **Alice's states** | \|+⟩ | \|−⟩ | \|0⟩ | \|0⟩ | \|1⟩ | \|−⟩ | \|0⟩ | \|1⟩ | \|+⟩ | ... |
| **Bob's bases** | X | Z | X | Z | X | X | Z | X | X | ... |
| **Bob's states (a priori)** | \|+⟩ | ? | ? | \|0⟩ | ? | \|−⟩ | \|0⟩ | ? | \|+⟩ | ... |
| **Bob's states (measured)** | \|+⟩ | \|0⟩ | \|−⟩ | \|0⟩ | \|+⟩ | \|−⟩ | \|0⟩ | \|−⟩ | \|+⟩ | ... |

In column 1, Alice and Bob chose different bases. The state Alice sent is:

$$|{-}\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$$

This gives a **50% chance** of Bob measuring |0⟩ and a **50% chance** of measuring |1⟩ — so the outcome cannot be predicted in advance.

---

## Step 3: Public Discussion of Bases

Alice and Bob publicly share **which basis** they chose in each round — but **not** the actual bits or measurement results.

For all columns where they chose the **same basis**, their results are guaranteed to agree. All other columns are discarded.

**Keeping only matching-basis columns:**

| Index | 0 | 1 | 2 | 3 | 4 | ... |
|---|---|---|---|---|---|---|
| **Alice's bits** | 0 | 0 | 1 | 0 | 0 | ... |
| **Alice's bases** | X | Z | X | Z | X | ... |
| **Alice's states** | \|+⟩ | \|0⟩ | \|−⟩ | \|0⟩ | \|+⟩ | ... |
| **Bob's bases** | X | Z | X | Z | X | ... |
| **Bob's states (measured)** | \|+⟩ | \|0⟩ | \|−⟩ | \|0⟩ | \|+⟩ | ... |
| **Bob's bits** | 0 | 0 | 1 | 0 | 0 | ... |

Alice has successfully transmitted the bit string **00100...** to Bob. Using 5-bit strings:

$$4 = 0 \times 2^4 + 0 \times 2^3 + 1 \times 2^2 + 0 \times 2^1 + 0 \times 2^0$$

> **Note:** On average, roughly **50%** of qubits will have matching bases and be kept. The rest are discarded.

---

## Step 4: Verify and Send Secret

Before using the key, Alice and Bob compare a **random subset** of their classical bits over a public channel.

- A **small** disagreement rate → likely due to quantum noise or hardware errors.
- A **large** disagreement rate → an eavesdropper is likely present!

They then use the remaining bits as a **one-time pad** to encrypt and decrypt secret messages over a classical channel — without ever transmitting the pad itself.

> **Why is intercepting the classical channel useless?**  
> Alice and Bob only shared their *basis choices* publicly — not the bits. Knowing the basis alone does not reveal what bit was sent or measured. That information exists only on Alice's and Bob's machines.

> **What about intercepting the quantum channel?**  
> Any eavesdropper (Eve) who measures a qubit in transit will disturb its state, introducing detectable errors in Step 4. This is the core security guarantee of BB84.
