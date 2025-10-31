# BMAD-JIRA-Integration-Documentation-MCP-Server

# Jira MCP Server Setup & BMAD Integration Guide

This comprehensive guide shows how to replicate the complete Jira MCP (Model Context Protocol) server setup with BMAD (Business Methodology for Agile Development) integration that we built today.

## 🎯 What We Built Today

- ✅ **Jira MCP Server Integration** - Standardized AI agent connectivity to Jira
- ✅ **BMAD Kanban Workflows** - Complete development workflows with Jira tracking
- ✅ **Real Jira Issue Creation** - KAN-39, KAN-40, KAN-41 created and managed
- ✅ **Todo App with Dark Mode** - Full-featured React app with Jira sync
- ✅ **Multiple Workflow Demos** - Advanced filtering, dark mode, ecommerce planning
- ✅ **GitHub PR Integration** - Automated PR creation and linking

## 📋 Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- Atlassian Jira account with API access
- GitHub account (for PR integration)
- Basic knowledge of terminal commands

---

## 🚀 Step 1: Initial Setup & Jira MCP Server Installation

### 1.1 Clone the Repository
```bash
git clone https://github.com/bmad-code-org/BMAD-METHOD.git
cd BMAD-METHOD
```

### 1.2 Install Global Dependencies
```bash
# Install Jira MCP server globally
npm install -g @aashari/mcp-server-atlassian-jira

# Verify installation
npx @aashari/mcp-server-atlassian-jira --help
```

### 1.3 Set Up Jira API Token

#### Option A: Create New API Token (Recommended)
1. Go to: `https://id.atlassian.com/manage-profile/security/api-tokens`
2. Click "Create API token"
3. Name it: `BMAD MCP Integration`
4. Copy the token immediately (you won't see it again!)

#### Option B: Use Existing Token
- Make sure your existing token is still active
- Note your Atlassian site name (without `.atlassian.net`)

### 1.4 Create MCP Configuration File

Create `mcp-config.json` in the project root:

```json
{
    "mcpServers": {
        "atlassian-jira": {
            "command": "npx",
            "args": [
                "@aashari/mcp-server-atlassian-jira"
            ],
            "env": {
                "ATLASSIAN_SITE_NAME": "your-site-name",
                "ATLASSIAN_USER_EMAIL": "your-email@domain.com",
                "ATLASSIAN_API_TOKEN": "your-api-token-here"
            }
        }
    }
}
```

**Replace with your actual values:**
- `ATLASSIAN_SITE_NAME`: Your Jira site name (e.g., `disandup6`)
- `ATLASSIAN_USER_EMAIL`: Your Atlassian account email
- `ATLASSIAN_API_TOKEN`: Your API token from step 1.3

---

## 🔧 Step 2: MCP Client Wrapper Setup

### 2.1 Install MCP Client Dependencies
```bash
npm install
```

### 2.2 Test MCP Client Connection
```bash
# Test the MCP client
node test-mcp-client.js
```

**Expected Output:**
```
Testing Jira MCP Client...
Found 1 projects:
- KAN: JIRA BMAD INTEGRATION
Found 4 statuses:
- 10000: To Do
- 10001: In Progress
- 10002: In Review
- 10003: Done
✅ MCP Client tests completed successfully!
```

### 2.3 Update MCP Client (if needed)

The `jira-mcp-client.js` file contains parsing logic for the MCP server output. If you encounter parsing issues, the client automatically handles the markdown-formatted responses from the MCP server.

---

## 🛠️ Step 3: Todo App Setup with Jira Integration

### 3.1 Backend Setup
```bash
cd todo-app

# Install backend dependencies
npm install

# Create environment file
cp .env.example .env
```

Edit `.env` file:
```env
PORT=3001
NODE_ENV=development
JIRA_BASE_URL=https://your-site.atlassian.net
JIRA_EMAIL=your-email@domain.com
JIRA_API_TOKEN=your-api-token-here
GITHUB_TOKEN=your-github-token-here
USE_MCP=true
```

### 3.2 Frontend Setup
```bash
cd frontend

# Install frontend dependencies
npm install

# Remove conflicting Tailwind config (if exists)
rm -f tailwind.config.js
```

### 3.3 Start the Applications

#### Terminal 1: Backend
```bash
cd todo-app
npm start
# Server runs on http://localhost:3001
```

#### Terminal 2: Frontend
```bash
cd todo-app/frontend
npm start
# App runs on http://localhost:3000
```

### 3.4 Test Todo App Features

1. **Open http://localhost:3000**
2. **Test Dark Mode**: Click the moon/sun icon in header
3. **Test Jira Integration**: Create a task and check your Jira board
4. **Test Keyboard Shortcuts**:
   - `Ctrl+/` - Toggle dark mode
   - `Ctrl+N` - Add new task
   - `Ctrl+A` - Select all tasks

---

## 🎯 Step 4: Run BMAD Kanban Workflows

### 4.1 Test Basic Workflow
```bash
# Test MCP connection
node test-mcp-client.js
```

### 4.2 Run Advanced Filtering Workflow
```bash
node bmad-kanban-workflow.js
```
**Creates:** KAN-39 (Advanced Filtering & Search)

### 4.3 Run Dark Mode Workflow
```bash
node dark-mode-kanban-workflow.js
```
**Creates:** KAN-40 (Dark Mode Implementation)

### 4.4 Run Ecommerce Sprint Planning
```bash
node ecommerce-sprint-planning-workflow.js
```
**Creates:** KAN-41 (Ecommerce Sprint Planning)

---

## 📊 Step 5: Verify Jira Integration

### 5.1 Check Your Jira Board
- URL: `https://your-site.atlassian.net/jira/software/projects/KAN/boards/1`
- You should see issues: KAN-39, KAN-40, KAN-41

### 5.2 Verify Issue Details
Each issue should have:
- ✅ Proper title and description
- ✅ Status transitions (To Do → In Progress → In Review → Done)
- ✅ Completion notes in comments
- ✅ Linked GitHub PRs

### 5.3 Test MCP Server Directly
```bash
# List projects
ATLASSIAN_SITE_NAME=your-site ATLASSIAN_USER_EMAIL=your-email ATLASSIAN_API_TOKEN=your-token npx @aashari/mcp-server-atlassian-jira ls-projects --limit 5

# List statuses
ATLASSIAN_SITE_NAME=your-site ATLASSIAN_USER_EMAIL=your-email ATLASSIAN_API_TOKEN=your-token npx @aashari/mcp-server-atlassian-jira ls-statuses
```

---

## 🔧 Step 6: Troubleshooting

### 6.1 MCP Client Issues
```bash
# If MCP client shows 0 projects
node test-mcp-client.js
# Check your mcp-config.json credentials
```

### 6.2 Jira API Issues
```bash
# Test direct API access
curl -u "your-email:your-token" -X GET "https://your-site.atlassian.net/rest/api/3/project" -H "Accept: application/json"
```

### 6.3 Frontend Issues
```bash
# Clear node_modules and reinstall
cd todo-app/frontend
rm -rf node_modules package-lock.json
npm install
```

### 6.4 Common Errors

#### "Cannot find module 'tailwindcss'"
- Remove `tailwind.config.js` file
- The app uses custom CSS variables, not Tailwind classes

#### "Client must be authenticated"
- Check your API token is valid
- Verify site name doesn't include `.atlassian.net`
- Ensure email matches your Atlassian account

#### "No projects found"
- Verify you have access to projects in Jira
- Check if KAN project exists in your instance

---

## 📁 Project Structure

```
BMAD-METHOD/
├── mcp-config.json                 # MCP server configuration
├── jira-mcp-client.js             # MCP client wrapper
├── test-mcp-client.js             # MCP connection test
├── bmad-kanban-workflow.js        # Advanced filtering workflow
├── dark-mode-kanban-workflow.js   # Dark mode workflow
├── ecommerce-sprint-planning-workflow.js  # Sprint planning workflow
├── todo-app/                      # Main application
│   ├── server.js                  # Express backend
│   ├── services/
│   │   └── jiraService.js         # Jira integration service
│   └── frontend/                  # React frontend
│       ├── src/
│       │   ├── App.js            # Main React component
│       │   └── App.css           # Dark mode styles
│       └── package.json
└── docs/                         # Documentation
```

---

## 🎨 Features Implemented

### ✅ MCP Integration
- Standardized Jira connectivity for AI agents
- Read operations: projects, issues, statuses, comments
- Write operations: create/update issues, add comments
- Hybrid approach: MCP for reads, direct API for writes

### ✅ Todo App Features
- **Dark Mode**: Complete theme system with persistence
- **Jira Sync**: Automatic issue creation and status updates
- **Advanced Filtering**: Multi-criteria search and filtering
- **Bulk Actions**: Select, delete, categorize multiple tasks
- **Keyboard Shortcuts**: Power user features
- **Responsive Design**: Mobile and desktop optimized

### ✅ BMAD Workflows
- **Kanban Process**: To Do → In Progress → In Review → Done
- **Completion Notes**: Detailed audit trail for each task
- **GitHub Integration**: Automatic PR creation and linking
- **Real Jira Issues**: Actual issue creation and management
- **Transparency**: Complete development process tracking

---

## 🔐 Security Notes

- **API Tokens**: Never commit tokens to version control
- **Environment Variables**: Use `.env` files for sensitive data
- **Access Control**: Limit Jira project access to necessary users
- **Token Rotation**: Regularly rotate API tokens for security

---

## 🚀 Next Steps

### Immediate Tasks
1. ✅ MCP server configured and tested
2. ✅ Todo app with dark mode running
3. ✅ Kanban workflows creating real Jira issues
4. ✅ GitHub PR integration working

### Sprint 1 (Azure Infrastructure)
Based on our ecommerce sprint planning:
- Set up Azure resource groups
- Configure Azure App Service
- Implement Azure AD integration
- Set up CI/CD pipelines

### Advanced Features
- Multi-tenant support
- Advanced analytics dashboard
- Mobile app development
- AI-powered task suggestions

---

## 📞 Support

If you encounter issues:

1. **Check the troubleshooting section above**
2. **Verify your Jira credentials and permissions**
3. **Test MCP server connection independently**
4. **Check the terminal output for specific error messages**

**Your Jira Board:** `https://your-site.atlassian.net/jira/software/projects/KAN/boards/1`

---

## 🎉 Success Checklist

- [ ] MCP server installed and configured
- [ ] Jira API token created and tested
- [ ] MCP client wrapper working (shows projects/statuses)
- [ ] Todo app backend running on port 3001
- [ ] Todo app frontend running on port 3000
- [ ] Dark mode toggle working in UI
- [ ] Kanban workflows creating Jira issues
- [ ] GitHub PR integration functional
- [ ] All features tested and verified

**Congratulations!** 🎉 You now have a complete BMAD system with Jira MCP integration, just like we built today!

---

*Documentation created on: October 31, 2025*
*BMAD Analyst Agent - Comprehensive Setup Guide*</content>
<parameter name="filePath">/Users/disandup/Desktop/JIRA MCP/BMAD-METHOD/JIRA-MCP-SETUP-GUIDE.md
