# ObShare - Obsidian Feishu Docs Sync & Share Plugin

> 🚀 **One-time Setup, Easy to Use** - A Feishu Doc-based solution for Obsidian note syncing and sharing

[中文](README.md) | [English](README-EN.md)

[![Version](https://img.shields.io/badge/version-1.2.0-blue.svg)](https://github.com/your-repo/ob-share)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Obsidian](https://img.shields.io/badge/Obsidian-1.9.12+-purple.svg)](https://obsidian.md/)

## 📋 Table of Contents

- [Version Updates](#version-updates)
- [Core Features](#core-features)
- [Quick Start](#quick-start)
- [Feature Details](#feature-details)
- [Security & Privacy](#security--privacy)
- [FAQ](#faq)

## 👀 Version Updates

### v1.2.0 (2025-01)
- ✨ **Settings UI Optimization** - Better organized feature sections and clearer configuration
- 🔗 **Wikilink Mode** - Support for uploading all wikilinked documents together
- 🖼️ **Image Upload Enhancement** - Fixed issues with pasted image uploads
- 📊 **Mermaid Support** - Automatic conversion of Mermaid diagrams to PNG images
- 📝 **YAML Adaptation** - Support for YAML frontmatter processing and display
- 🎨 **SVG Support** - Added support for SVG image format
- 🔍 **Debug Mode** - Added audit logs (debug mode) for full upload process traceability
- 📁 **Folder Mapping** - Support for mapping different Obsidian folders to different Feishu folders
- 🔄 **Smart Update** - Support for incremental updates of uploaded documents to avoid duplication
- 🎯 **Callout Conversion** - Automatic conversion of Obsidian Callouts to Feishu highlight blocks
- 🔐 **Code Optimization** - Improved code standards and simplicity to meet Obsidian official plugin review requirements

## ✨ Core Features

### 🔒 Privacy First
🛡️ **Local Encryption Storage** - All sensitive configuration data (App ID, App Secret, User ID, etc.) are encrypted locally using AES-GCM 256-bit encryption
🔐 Zero Data Collection - The plugin collects, analyzes, or shares no user data; all processing occurs locally
👁️ Fully Transparent - Open-source code, auditable, with no monitoring, tracking, or ads
🚫 No Network Listening - Communicates with the Feishu API only upon explicit user action

### 🎯 Powerful Format Conversion
- **📤 One-Click Upload** - Quickly share current document to Feishu via right-click menu or command palette
- **🎨 Intelligent Conversion** - Automatically converts various Obsidian formats (Callout, YAML, Mermaid, etc.)
- **🖼️ Image Handling** - Automatically uploads local images (supports PNG, JPG, SVG, etc.)
- **🔗 Wikilink Support** - Automatically handles wikilink references, with option to upload referenced documents
- **📊 Mermaid Diagrams** - Automatically renders Mermaid code as PNG images
- **⚙️ Flexible Permissions** - Fine-tune document visibility, copy permissions, download permissions, etc.

### 📊 Convenient Management
- **📋 Upload History** - Complete upload records with ability to reconfigure permissions and delete documents
- **🔄 Smart Update** - Detects uploaded documents, supports incremental updates instead of duplication
- **📁 Folder Mapping** - Support for mapping different Obsidian folders to different Feishu folders
- **📈 Usage Statistics** - API call count tracking to help manage usage frequency
- **🔍 Debug Mode** - Detailed debug logs for troubleshooting issues

## 🚀 Quick Start

### Step 1: Install the Plugin

#### Method 1: Via Obsidian Community Plugins (Recommended)
1. In Obsidian, open `Settings` → `Community plugins`
2. Disable `Safe mode`
3. Click `Browse` and search for "ObShare" to install
4. Enable the plugin

#### Method 2: Manual Installation
1. Visit [GitHub Releases](https://github.com/your-repo/ob-share/releases) to download the latest version
2. Extract files to `<your Obsidian vault>/.obsidian/plugins/obshare/` directory
3. Enable the plugin in Obsidian settings

### Step 2: Configure Your Feishu Application (One-Time Only)

> ⏱️ **Estimated setup time: 5–10 minutes**

#### 📋 Preparation Checklist
- [ ] Feishu account
- [ ] Created Feishu application
- [ ] Obtained application credentials
- [ ] Created target folder

#### 🔧 Detailed Configuration Steps

**Complete Configuration Guide:** Please refer to [Quick Setup for ObShare](https://itlueqqx8t.feishu.cn/docx/XUJmdxbf7octOFx3Vt0c3KJ3nWe)

1. **Create Feishu Application**
   - Visit [Feishu Open Platform](https://open.feishu.cn/)
   - Create an enterprise self-built application
   - Obtain `App ID` and `App Secret`

2. **Configure Application Permissions**
   - Add cloud document related permissions

3. **Obtain Required Information**
   - 📱 **User ID**: Your Feishu user identifier
   - 📁 **Folder Token**: Target upload folder identifier

4. **Plugin Configuration**
   - Open Obsidian Settings → ObShare
   - Fill in the four required pieces of information above
   - Click "Test Connection" to validate configuration

### Step 3: Start Using

#### 🎯 Three Upload Methods

1. **Command Palette**: `Ctrl/Cmd + P` → Search "Share current document to Feishu"
2. **Right-click Menu**: Right-click in the file list → "Share this page"
3. **Toolbar Button**: Click the share icon in the left toolbar

<img width="172" height="76" alt="Toolbar button" src="https://github.com/user-attachments/assets/444b543b-f1ee-4633-96d9-86215ab19eaf" />
<img width="597" height="332" alt="Right-click menu" src="https://github.com/user-attachments/assets/c50fc22f-9e09-49be-bc84-6529560f5764" />

#### ⚙️ Permission Settings

After uploading, you can easily configure document permissions:
- **🌐 Public Access**: Allow anyone with the link to view
- **📋 Allow Copying**: Permit viewers to copy content
- **📄 Allow Downloading**: Permit creating copies, printing, and downloading

<img width="564" height="510" alt="Permission settings" src="https://github.com/user-attachments/assets/9af947b6-dcf8-4d72-b908-cda0cef8fd62" />

## 🎨 Feature Details

### 📝 Format Conversion Support

#### Callout Conversion
Obsidian Callout syntax is automatically converted to Feishu highlight blocks:
```markdown
> [!note] Title
> This is a note block
```

#### YAML Frontmatter
YAML configuration at the beginning of documents is inserted as an info block:
```yaml
---
title: My Note
tags: [tag1, tag2]
date: 2025-01-01
---
```

#### Mermaid Diagrams
Mermaid code is automatically rendered as PNG images and uploaded:
```mermaid
graph TD
    A[Start] --> B[Process]
    B --> C[End]
```

#### Image Handling
- Supports automatic upload of local images (PNG, JPG, GIF, SVG, etc.)
- Automatically converts image links to Feishu format
- SVG images are automatically converted to PNG format

### 🔗 Wikilink Mode

When wikilink mode is enabled, uploading documents will automatically handle wikilink references:
- Automatically recognizes `[[link]]` syntax in documents
- Option to upload referenced documents together
- Automatically sets the same permissions for referenced documents
- Records reference relationships in upload history

### 🔄 Smart Update Mode

When smart update is enabled, the plugin will:
- Detect if a document has been uploaded before
- Perform incremental updates on uploaded documents
- Avoid creating duplicate documents
- Keep document links unchanged

### 📁 Folder Mapping Feature

Support for mapping different Obsidian folders to different Feishu folders:
1. Enable "Folder Mapping Feature" in settings
2. Add mapping rules (Obsidian path → Feishu folder Token)
3. Automatically selects target folder based on document location during upload

Example configuration:
- `Work Notes/Project A` → Feishu Folder A
- `Personal Notes/Learning` → Feishu Folder B

### 📊 Usage Statistics & Management

In the plugin settings page, you can:
- View monthly API call count
- View uploaded document count statistics
- Manage all upload history records
- Reconfigure document permissions
- Delete uploaded documents

<img width="819" height="533" alt="Settings page" src="https://github.com/user-attachments/assets/81f2f411-49f9-4211-a807-f6e39c00562d" />

### 🔍 Debug Mode

After enabling "Debug Logging" in settings:
- All operations output detailed logs to browser console
- View API call details
- Facilitate troubleshooting upload issues
- Audit every step of the upload process

## 🛡️ Security & Privacy

### 🔐 Data Encryption

- **Encryption Algorithm**: AES-GCM 256-bit
- **Key Generation**: Fixed key derived from device-specific characteristics
- **Encrypted Data**: App ID, App Secret, Folder Token, User ID
- **Storage Location**: Only within your local `data.json` file

### 🔒 Data Flow

```
Your Device ←→ Feishu API
     ↑
   Only this path
```

**Data flows exclusively between your device and Feishu—never passes through any third-party server.**

### 🛡️ Privacy Commitment

- **Zero Data Collection** - The plugin collects, analyzes, or shares no user data
- **Fully Transparent** - Open-source code, auditable, with no monitoring, tracking, or ads
- **No Network Listening** - Communicates with the Feishu API only upon explicit user action
- **Local Processing** - All format conversion and processing occurs locally

## 📋 System Requirements

- **Obsidian**: 1.9.12 or higher
- **Platform**: Windows, macOS, Linux
- **Network**: Requires access to Feishu API (open.feishu.cn)

## 🆘 FAQ

### Q: I can't upload after configuration?
**A:** Please check:
1. Is your network connection stable?
2. Are Feishu application permissions correctly configured (cloud document permissions required)?
3. Are your User ID and Folder Token correct?
4. Click "Test Connection" to validate your settings
5. Enable debug logging to view detailed error information

### Q: The uploaded document formatting is incorrect?
**A:** The plugin automatically converts standard formats. Some complex or non-standard Markdown documents may require manual adjustment. If you encounter issues or wish us to optimize specific cases in future versions, please fill out our [User Experience Survey](https://f.wps.cn/g/DLUqR4jB).

### Q: How do I delete an uploaded document?
**A:** Delete it from the "Upload History" in plugin settings. This removes both your upload record and the corresponding cloud document on Feishu—but does not affect your local Obsidian file.

### Q: I'm concerned about data security?
**A:** The plugin is fully open-source—you can audit the code. All sensitive data is encrypted with AES-GCM 256-bit encryption and never uploaded to any third-party server.

### Q: Does this plugin collect my data?
**A:** Absolutely not. This plugin uses your own Feishu API keys to convert formats locally, call Feishu APIs, and upload directly to Feishu servers. All actions are under your full control and involve no third-party servers.

### Q: Can I upload all my content to Feishu Doc?
**A:** Considering limitations on Feishu storage space and API quotas, it's recommended to control upload frequency appropriately. Additionally, if you enable public internet access for your documents, you must comply with Feishu's governance policies. Once enabled, anyone with the link can access the document. As the document owner, you are responsible for ensuring its legal and compliant use. Any disputes arising from this are unrelated to this plugin.

### Q: What's the difference between Wikilink Mode and Smart Update?
**A:**
- **Wikilink Mode**: Automatically handles `[[link]]` references in documents, with option to upload referenced documents together
- **Smart Update**: Detects if documents have been uploaded before, performs incremental updates instead of creating duplicates

### Q: How do I use the Folder Mapping feature?
**A:**
1. Enable "Folder Mapping Feature" in settings
2. Add mapping rules, specifying Obsidian folder paths and corresponding Feishu folder Tokens
3. The plugin will automatically select the target folder based on document location during upload
4. If the document path doesn't match any mapping rules, the default folder Token is used

## 🤝 Contribute

Pull requests and issues are welcome!

If you have any suggestions or encounter issues, please:
- Submit a [GitHub Issue](https://github.com/Linkai-W/ObShare-Batch/issues)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Obsidian](https://obsidian.md/) - The finest note-taking app
- [Feishu Open Platform](https://open.feishu.cn/) - Providing powerful APIs and exceptionally clear documentation
- All contributors and users for your support

---

**🔗 Related Links**
- [Configuration Guide](https://itlueqqx8t.feishu.cn/docx/XUJmdxbf7octOFx3Vt0c3KJ3nWe)

**💡 If this plugin helps you, please give us a ⭐ Star!**



