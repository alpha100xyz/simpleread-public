# Privacy Policy for SimpleRead

**Effective Date:** December 1, 2025

## Introduction

Welcome to use **SimpleRead** (hereinafter referred to as "the App"). We take your personal privacy and data security very seriously. This Privacy Policy aims to clearly explain how we handle your data.

**In short: The App is a purely local reading tool. We do not collect, store, or upload any of your personal information or document data. Network access is only used to download necessary rendering resources (such as mathematical formula libraries, fonts, and document images) when reading Markdown files, and these resources are automatically cached for offline use.**

## 1. Information We Collect

**The App does not collect any personal information.**

While using the App, we **do not** transmit, collect, or store any of the following information via the network:

*   **Personal Identity Information:** We do not collect your name, email address, phone number, or account information.
*   **Device Information:** We do not collect your device IMEI, MAC address, advertising IDs (IDFA/AAID), or location information.
*   **Usage Data:** We do not collect your usage habits, click records, or crash logs.
*   **Document Content:** All documents (TXT, Markdown, EPUB, PDF, etc.) you read using the App remain solely on your local device. We cannot access them.
*   **Network Resources:** When rendering Markdown documents, the App may download necessary resources (such as mathematical formula libraries, fonts, images) from CDN services, but these requests do not contain any personal information or document content.

## 2. Permissions Usage

To provide core reading functionality, the App may request the following permissions. These permissions are used solely to run within your device's local environment:

*   **Storage Permissions (Read/Write External Storage)**:
    *   **Purpose:** To open the document files you choose to import and to save your reading preferences (such as font size and dark mode status).
    *   **Clarification:** The App only reads files you explicitly select to import. It does not scan or read other private files on your device.

*   **Internet Permission (Network Access)**:
    *   **Purpose:** To download necessary rendering resources when displaying Markdown documents (see Section 3 for details).
    *   **Clarification:** Network access is only used for downloading resources required for document rendering. The App never uploads your documents or personal information.

## 3. Network Access (Internet Permission)

To provide the best Markdown reading experience, the App may need to access the internet in the following scenarios:

*   **Mathematical Formula Rendering (MathJax)**:
    *   When your Markdown document contains LaTeX mathematical formulas (e.g., `$E=mc^2$` or `$$...$$`), the App may download the MathJax JavaScript library from CDN services to render the formulas.
    *   **First Access Only:** These libraries are cached locally after the first successful download and will be used offline subsequently.

*   **Code Syntax Highlighting (Prism.js)**:
    *   When your Markdown document contains code blocks, the App may download the Prism.js library and related syntax highlighting resources from CDN services.
    *   **Automatic Caching:** These resources are cached locally after the first download for offline use.

*   **Custom Fonts**:
    *   If your Markdown document references web fonts (e.g., Google Fonts), the App may download these font files from the corresponding CDN.
    *   **Optional:** This only occurs when your document explicitly references external fonts.

*   **External Stylesheets (CSS)**:
    *   If your Markdown document references external CSS style files, the App may load these resources to maintain document styling.

*   **Network Images**:
    *   If your Markdown document contains network images (HTTP/HTTPS links), the App will download and cache these images.
    *   **User Controlled:** This only occurs when you open documents containing network images.

**Important Notes:**
*   **On-Demand Loading:** Network access only occurs when rendering Markdown documents that require these resources. The App does not proactively connect to the network when idle.
*   **Automatic Caching:** All downloaded resources (JavaScript libraries, CSS files, fonts, images) are automatically cached locally for offline use. After the initial download, these resources will be loaded from local cache.
*   **No Data Upload:** Even when accessing the network, the App only downloads necessary rendering resources and **never uploads your document content or personal information**.
*   **No Tracking:** These network requests are purely for resource loading and do not contain any tracking parameters, analytics data, or user identification information.
*   **Standard CDN Services:** All resources are downloaded from trusted, industry-standard CDN services (such as jsDelivr, cdnjs, etc.).

## 4. Data Storage and Protection

*   **Local Storage:** All data generated by the App (including library lists, reading progress, bookmarks, settings, and cached resources) is stored internally on your Android device.
*   **No Cloud Sync:** The App has no backend server and does not provide cloud synchronization services. If you delete the App or switch devices, local data within the App (such as reading progress) cannot be automatically restored.
*   **File Security:** Your document files are always kept on your device. The App will not upload files to any server.
*   **Cache Management:** Cached network resources (images, libraries) are stored in the App's private storage directory and can be cleared through system settings.

## 5. Third-Party Services and SDKs

*   **No Ads:** The App is completely free and ad-free. It does not contain any third-party advertising SDKs.
*   **No Analytics or Tracking:** The App does not integrate any third-party data analysis tools (such as Google Analytics, Firebase, etc.) and does not track your user behavior.
*   **CDN Services:** The App may download rendering resources from public CDN services (such as jsDelivr, cdnjs). These services are used solely for resource delivery and do not collect personal information.

## 6. Children's Privacy

We are committed to protecting children's privacy. Since the App does not collect any personal information, we do **not** knowingly collect personal information from children under the age of 13 (or the age specified by local laws).

## 7. Data Management and Deletion

Since all data is stored locally on your device:
*   **Clear Cache:** You can clear cached network resources (images, libraries) via your Android system settings: "Settings - Apps - SimpleRead - Storage - Clear Cache".
*   **Clear Data:** You can delete all local configurations and reading records generated by the App via your Android system settings: "Settings - Apps - SimpleRead - Storage - Clear Data".
*   **Uninstall App:** If you uninstall the App, all local cache data and settings related to the App will be automatically deleted by the system (your original document files will usually remain in your file manager unless you delete them manually).

## 8. Updates to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in laws, regulations, or App features. Since the App does not collect user contact information, we recommend that you check the latest Privacy Policy periodically on the App settings page or the App Store details page. As long as the core functionality of the App remains unchanged, we promise that our core principle of "No Personal Data Collection" will not change.

## 9. Contact Us

If you have any questions or suggestions regarding this Privacy Policy, please contact us via:

*   **Email:** dev.jiangxu@gmail.com

---

**Thank you for trusting SimpleRead. We are committed to protecting your privacy while providing the best reading experience.** 

---
© 2025 SimpleRead. All rights reserved.
