# X_Cipher_Y: Encryption and Decipherment Explained

This document details the inner workings of the `X_Cipher_Y` class, outlining its encryption process, the 'keys' it uses, and a discussion on how one might approach decipherment without explicitly storing all generated parameters.

## 1. The Encryption Idea

The `X_Cipher_Y` class encrypts a given text by transforming each token into a vector representation, and then applying a matrix transformation. The process can be broken down into the following steps:

### a. Tokenization and Unique ID Assignment

*   The input `text` is first split into individual `tokens` (words).
*   To ensure reversibility and avoid collisions, each unique token is assigned a unique, sequential numeric ID. This mapping is stored in `self.token_to_id_map` and its reverse, `self.id_to_token_map`.
*   The `token_to_id(self, token)` method retrieves the unique numeric ID for a given token.

### b. Neural Network (NN) Transformation

*   The `NN(self)` method processes each token. For every token, its `token_numeric_id` is transformed into a 32-dimensional vector.
*   Each component `y` of this vector is calculated as `y = token_numeric_id * w`, where `w` is a randomly generated scaling factor (`torch.abs(torch.randn(1)) * len(self.token_to_id_map)`).
*   Crucially, these randomly generated `w` values for each component of every token's vector are stored in `self.nn_weights_w`.
*   The output of the `NN` method is a stack of these 32-dimensional vectors, one for each token.

### c. Matrix K Generation (`Matrix_K`)

*   The `Matrix_K(self, vector_dim)` method generates a diagonal matrix `Mat_k` of size `vector_dim` x `vector_dim` (which is 32x32 in our case).
*   Each diagonal element `k` is derived from a randomly chosen `theta` value and calculated as `2**torch.arctan(torch.sin(theta * vector_dim * i) + torch.cos(theta * vector_dim * i))`. This introduces another layer of randomness.
*   This `Mat_k` is stored as `self.encryption_matrix_K`.

### d. Polynomial (Matrix) Multiplication (`poly`)

*   The `poly(self, Mat_k, list_of_vectors)` method performs a matrix multiplication: `list_of_vectors` (from the NN) is multiplied by `Mat_k`.
*   This results in the `ciphered_output` tensor.

### e. Forward Pass

*   The `forward(self)` method orchestrates these steps: calls `NN()`, stores its output (`self.original_nn_vectors`), generates `Matrix_K()`, stores it (`self.encryption_matrix_K`), and then calls `poly()` to produce the final `ciphered_output`.

## 2. Decipherment (Current Implementation)

The `decipher(self, ciphered_tensor)` method reverses the encryption process, currently relying on the stored parameters:

1.  **Inverse Matrix Multiplication:** It inverts `self.encryption_matrix_K` to obtain `Mat_k_inverse` and multiplies `ciphered_tensor` by this inverse to reconstruct the `list_of_vectors` that were output by the `NN` method (`reconstructed_vectors`).
2.  **Recover Numeric IDs:** For each token's `reconstructed_vector`, it uses the corresponding stored `self.nn_weights_w` to reverse the `y = token_numeric_id * w` operation, thereby recovering the `token_numeric_id` (by calculating `y / w`).
3.  **Recover Text:** Finally, it uses `self.id_to_token_map` to convert the `recovered_token_numeric_ids` back into the original text tokens and reconstruct the full `recovered_text`.

## 3. The "Keys" of the Encryption

In the current implementation, the "keys" necessary for successful decipherment are distributed across several stored parameters:

*   **Vocabulary Mapping:** `self.token_to_id_map` and `self.id_to_token_map`: These define the mapping between actual words and their numeric representations. They must be consistent between encryption and decipherment.
*   **NN Randomness (`w` values):** `self.nn_weights_w`: These are the specific 32 random `w` values generated for *each token* during the `NN` transformation. Without these, isolating the `token_numeric_id` from the transformed `y` value is impossible.
*   **Matrix K Randomness (`k` values):** `self.encryption_matrix_K`: This is the specific diagonal matrix used for the final transformation. Its inverse is required to reverse the matrix multiplication.

**Critically, the current design stores these 'keys' directly within the `X_Cipher_Y` instance after encryption.**

## 4. Challenge: Decipherment Without Storing Parameters

As correctly identified, storing all parameters (`self.encryption_matrix_K` and `self.nn_weights_w`) directly within the cipher instance presents a significant security vulnerability. If an attacker gains access to the instance or its state, the cipher is completely broken. The challenge is to enable decipherment *without* retaining these specific, dynamically generated parameters.

### Why it's difficult with the current design:

*   **`encryption_matrix_K`:** Each time `Matrix_K` is called, it generates a new set of random `theta` values, leading to a unique `Mat_k`. If this `Mat_k` is not stored, there is no way for the deciphering party to know what matrix to invert unless they can perfectly regenerate it.
*   **`nn_weights_w`:** Similarly, the `w` values in the `NN` method are randomly generated for each token and each of its 32 vector components. Without storing them, there's no way to perform `token_numeric_id = y / w` because `w` is unknown.

### How to achieve decipherment without *storing* parameters (requiring *regeneration*):

The fundamental principle of symmetric-key cryptography suggests that the 'key' for encryption and decryption must be the same (or derivable from the same secret). To avoid storing the large `encryption_matrix_K` and `nn_weights_w` tensors explicitly, we would need to regenerate them deterministically during decipherment.

1.  **Shared Secret Seed:** Introduce a single, small, secret `seed` that is known to both the encrypting and decrypting parties. This `seed` becomes the actual cryptographic key.
2.  **Deterministic Randomness:** Modify `Matrix_K` and `NN` to use this `seed` to initialize their random number generators (e.g., `torch.manual_seed(seed)` or `np.random.seed(seed)`). This ensures that if the same `seed` is used, the exact same sequence of 'random' numbers (`theta` values for `Mat_k` and `w` values for `NN`) will be generated every time.
3.  **No Instance Storage:** The `X_Cipher_Y` class would *not* store `self.encryption_matrix_K` or `self.nn_weights_w` as instance attributes. Instead, these would be generated transiently during the `forward` pass (encryption) and regenerated during the `decipher` pass (decryption) using the shared `seed`.
4.  **Vocabulary Consistency:** The `token_to_id_map` and `id_to_token_map` would still need to be consistent. This implies either a fixed, universal vocabulary, or the vocabulary mapping itself being part of the shared secret or transmitted securely.
