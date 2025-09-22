# Research-Copilot

A sophisticated multi-agent AI research system that mimics human-like deep research capabilities. This project combines multiple specialized AI agents working together to analyze queries, plan research strategies, gather information, and synthesize comprehensive reports.

## 🚀 Overview

Research-Copilot is designed to go beyond simple search engines by providing intelligent, structured research reports. Instead of returning a list of links, it:

1. **Analyzes** your query to understand intent and scope
2. **Plans** a systematic research strategy using specialized agents
3. **Executes** the plan through coordinated agent workflows
4. **Synthesizes** findings into comprehensive, well-structured reports

## 🏗️ Architecture

### Multi-Agent System

The system uses a team of specialized AI agents orchestrated by a central controller:

#### Core Agents

- **🧠 Planning Agent**: Analyzes queries and creates dynamic research plans
- **🔍 Search Agent**: Fetches relevant information from web sources
- **🧹 Filtering Agent**: Cleans, deduplicates, and filters search results
- **🤔 Reasoning Agent**: Provides direct answers using internal knowledge
- **📊 Analysis Agent**: Synthesizes information into structured reports
- **📝 Report Agent**: Generates final comprehensive reports

#### System Components

- **Orchestrator**: Central controller managing agent workflows
- **Task Manager**: Tracks and coordinates task execution
- **WebSocket Manager**: Real-time communication with frontend
- **Database Layer**: Persistent storage for jobs, tasks, and results

## 📁 Project Structure

```
Research-Copilot/
├── main.py                          # Simple research simulator (legacy)
├── DeepResearchAgent/
│   ├── research_agent_backend/      # FastAPI backend
│   │   ├── agents/                  # Specialized AI agents
│   │   │   ├── planning.py         # Research planning logic
│   │   │   ├── search.py           # Web search capabilities
│   │   │   ├── filtering.py        # Result filtering and deduplication
│   │   │   ├── analysis.py         # Information synthesis
│   │   │   └── reasoning.py        # Direct reasoning capabilities
│   │   ├── api/                    # API routes and authentication
│   │   ├── config/                 # Configuration settings
│   │   ├── database_layer/         # Database abstraction layer
│   │   ├── llm_providers/          # LLM integration (Google Gemini)
│   │   ├── main.py                 # FastAPI application entry point
│   │   ├── orchestrator.py         # Central workflow coordinator
│   │   ├── task_manager.py         # Task execution management
│   │   └── websocket_manager.py    # Real-time communication
│   └── research_agent_frontend/    # React.js frontend
│       ├── src/
│       │   ├── components/         # React components
│       │   ├── contexts/           # React context providers
│       │   └── services/           # API communication
│       └── package.json           # Frontend dependencies
└── README.md                       # This file
```

## 🛠️ Setup Instructions

### Prerequisites

- Python 3.8+
- Node.js 16+
- Google API Key (for Gemini LLM)

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd Research-Copilot/DeepResearchAgent/research_agent_backend
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create environment file:**
   ```bash
   cp .env.example .env  # If available, or create new .env file
   ```

5. **Add your Google API key to `.env`:**
   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```

6. **Run the backend:**
   ```bash
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```

The backend will be available at `http://localhost:8000`

### Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd Research-Copilot/DeepResearchAgent/research_agent_frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

The frontend will be available at `http://localhost:3000`

## 🎯 Usage

### Web Interface

1. Open your browser and navigate to `http://localhost:3000`
2. Enter your research query in the search box
3. Click "Search" to start the research process
4. Watch the real-time progress as agents execute the research plan
5. View the final comprehensive report

### API Usage

The backend provides a REST API for programmatic access:

```bash
# Start a research job
curl -X POST "http://localhost:8000/start_job" \
  -H "Content-Type: application/json" \
  -d '{"query": "What is the impact of AI on software development jobs?"}'

# Check job status
curl "http://localhost:8000/status/{job_id}"

# Get all jobs
curl "http://localhost:8000/jobs"
```

### WebSocket Connection

For real-time updates, connect to the WebSocket endpoint:

```javascript
const ws = new WebSocket('ws://localhost:8000/ws/your_client_id');
ws.onmessage = function(event) {
  const data = JSON.parse(event.data);
  // Handle real-time updates
};
```

## 🔧 Configuration

### Backend Configuration

Key configuration options in `config/settings.py`:

- **Database**: SQLite by default, configurable for PostgreSQL
- **Output Directory**: Where reports are saved
- **LLM Provider**: Currently supports Google Gemini

### Frontend Configuration

The frontend connects to the backend via:
- **API Base URL**: `http://localhost:8000` (development)
- **WebSocket URL**: `ws://localhost:8000/ws/`

## 🧪 Research Process

### 1. Query Analysis
The Planning Agent analyzes your query to understand:
- Intent and scope
- Required research depth
- Information sources needed

### 2. Plan Generation
Creates a structured research plan with:
- Sequential task execution
- Agent assignments
- Parameter configuration

### 3. Execution
Agents work in coordination:
- **Search Agent**: Gathers web information
- **Filtering Agent**: Removes duplicates and irrelevant content
- **Reasoning Agent**: Applies logical analysis
- **Analysis Agent**: Synthesizes findings

### 4. Report Generation
Final report includes:
- Executive summary
- Detailed findings
- Source citations
- Structured markdown format

## 📊 Features

### Current Capabilities

- ✅ Multi-agent research coordination
- ✅ Real-time progress tracking
- ✅ Web search integration
- ✅ Intelligent result filtering
- ✅ Structured report generation
- ✅ WebSocket-based real-time updates
- ✅ Persistent job and task storage
- ✅ React-based modern UI

### Planned Enhancements

- 🔄 Integration with Llama 4 and DeepSeek R1
- 🔄 Multi-hop reasoning for complex queries
- 🔄 Personalized research feeds
- 🔄 Advanced knowledge graph construction
- 🔄 Enhanced source credibility analysis

## 🗄️ Database Schema

The system uses SQLite by default with the following key tables:

- **jobs**: Research job metadata and status
- **tasks**: Individual task execution details
- **results**: Task outputs and final reports

## 🔍 API Documentation

Once the backend is running, visit `http://localhost:8000/docs` for interactive API documentation.

## 🐛 Troubleshooting

### Common Issues

1. **Google API Key Error**
   - Ensure your API key is valid and has Gemini API access
   - Check the `.env` file is properly configured

2. **Database Connection Issues**
   - Verify SQLite database permissions
   - Check database file path in configuration

3. **WebSocket Connection Problems**
   - Ensure backend is running on port 8000
   - Check firewall settings

4. **Frontend Build Issues**
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility

## 🤝 Contributing

This is an open-source project. Contributions are welcome! Areas for improvement:

- Additional LLM provider integrations
- Enhanced agent capabilities
- UI/UX improvements
- Performance optimizations
- Documentation enhancements

## 📄 License

This project is part of the AI-Agents collection. Please refer to the main repository license.


## 🌟 Acknowledgments

This project explores advanced AI research capabilities and multi-agent coordination. Special thanks to the open-source community for the foundational technologies that make this possible.

---

**Note**: This is an experimental research project. The system is designed to demonstrate advanced AI research capabilities and should be used responsibly.
