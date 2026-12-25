# Vault_Prompt_Privacy

# Privacy Policy for Vault Prompt

**Last updated:** December 2026

Vault Prompt is built with a strict **local-only, zero-server** design. Your prompts, conversations, and custom redaction rules stay on your device.

## 1. Data We Collect
**None.** Vault Prompt does not collect, store, transmit, sell, or share any personal data, browsing history, prompts, or chat content.

## 2. How Your Data Is Processed
* All masking, unmasking, and formatting cleanup happen **100% locally inside your browser**.
* No external servers, APIs, databases, analytics, or third-party tracking scripts are used.
* Clipboard actions run only when you explicitly click a button in the extension popup.

## 3. Local Storage & Permissions
Vault Prompt requests only the minimum permissions needed to function:
* **`storage`**: Saves your custom redaction rules and toggle preferences locally inside your browser (`chrome.storage.local`). This data never leaves your device.
* **`activeTab`**: Reads and masks the current `chatgpt.com` tab only when you click an action button.
* **`clipboardWrite`**: Copies your cleaned or unmasked output to your system clipboard when requested.

## 4. Third-Party Services
Vault Prompt does not integrate with any third-party analytics, advertising, or cloud sync services. It only interacts with the active page on `https://chatgpt.com/`.

## 5. Changes to This Policy
If this policy is updated in a future version, the updated text will be posted on this page with a revised date.

## 6. Contact
If you have questions about this Privacy Policy, you can open an issue on this GitHub repository or email: **silverblack004@gmail.com**
