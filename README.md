# PDF RAG MCP Server
<img width="600" alt="image" src="https://github.com/user-attachments/assets/3aeb102a-6d7f-4d58-a15b-129e640b2e35" />

<img width="1614" alt="image" src="https://github.com/user-attachments/assets/2b6e12c0-48f1-49f8-8d50-db03da2d1ee8" />

A powerful document knowledge base system that leverages PDF processing, vector storage, and MCP (Model Context Protocol) to provide semantic search capabilities for PDF documents. This system allows you to upload, process, and query PDF documents through a modern web interface or via the MCP protocol for integration with AI tools like Cursor.

## Features

- **PDF Document Upload & Processing**: Upload PDFs and automatically extract, chunk, and vectorize content
- **Real-time Processing Status**: WebSocket-based real-time status updates during document processing
- **Semantic Search**: Vector-based semantic search across all processed documents
- **MCP Protocol Support**: Integrate with AI tools like Cursor using the Model Context Protocol
- **Modern Web Interface**: React/Chakra UI frontend for document management and querying
- **Fast Dependency Management**: Uses uv for efficient Python dependency management

## System Architecture

The system consists of:

- **FastAPI Backend**: Handles API requests, PDF processing, and vector storage
- **React Frontend**: Provides a user-friendly interface for managing documents
- **Vector Database**: Stores embeddings for semantic search
- **WebSocket Server**: Provides real-time updates on document processing
- **MCP Server**: Exposes knowledge base to MCP-compatible clients

## Quick Start

### Prerequisites

- [Python](https://www.python.org/downloads/) 3.12 or later
- [uv](https://github.com/astral-sh/uv) - Fast Python package installer and resolver
- [Node.js](https://nodejs.org/) (LTS) — required only if you need to rebuild the frontend
- Git
- Cursor (optional, for MCP integration)

> **Windows users**: After installing Node.js, open a new terminal session before running any `npm` commands so the updated PATH takes effect.

### Quick Installation and Startup with uv and run.py

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/PdfRagMcpServer.git
   cd PdfRagMcpServer
   ```

2. Install uv if you don't have it already:
   ```bash
   # Linux / macOS
   curl -sS https://astral.sh/uv/install.sh | bash

   # Windows (PowerShell)
   winget install astral-sh.uv
   ```

3. Install all dependencies using uv:
   ```bash
   uv sync
   ```

4. Start the application:
   ```bash
   uv run run.py
   ```

5. Access the web interface at [http://localhost:8000](http://localhost:8000)

6. Using with Cursor

Go to Settings → Cursor Settings → MCP → Add new global MCP server, and paste the following into your `~/.cursor/mcp.json` file:

```json
{
  "mcpServers": {
    "pdf-rag": {
      "url": "http://localhost:7800/mcp"
    }
  }
}
```

> **Note**: The MCP server runs on port **7800**, separate from the web interface on port 8000. Make sure you use the correct port in your MCP configuration.

You can also replace `localhost` with the host IP if the service is deployed remotely. After adding this config, the MCP server will appear in the Cursor MCP settings page — toggle it on to enable it:

<img width="742" alt="image" src="https://github.com/user-attachments/assets/d9b2c97c-c535-4d2a-bcf1-2d2c6343aeb3" />


### Building the Frontend (For Developers)

If you need to rebuild the frontend, you need [Node.js](https://nodejs.org/) (LTS) installed. On Windows you can install it with:

```powershell
winget install OpenJS.NodeJS.LTS
```

Then open a **new terminal** so the updated PATH takes effect.

#### Option 1: Using the provided script (recommended)

```bash
python build_frontend.py
```

This script will automatically:
- Install frontend dependencies (`npm install`)
- Build the frontend (`npm run build`)
- Copy the build output to `backend/static/`

> **Windows note**: The script automatically uses `npm.cmd` instead of `npm` on Windows, so no manual changes are needed.

#### Option 2: Manual build process

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Build the frontend
npm run build

# Create static directory if it doesn't exist
mkdir -p ../backend/static

# Copy build files
cp -r dist/* ../backend/static/
```

After building the frontend, you can start the application using the run.py script.

### Simple Production Setup

For a production environment where the static files have already been built:

1. Place your pre-built frontend in the `backend/static` directory
2. Install dependencies and start the server:
   ```bash
   uv sync
   uv run run.py
   ```

### Development Setup (Separate Services)

If you want to run the services separately for development:

#### Backend

1. Install dependencies from the project root:
   ```bash
   uv sync
   ```

2. Run the backend server:
   ```bash
   cd backend
   python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```

#### Frontend

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install the dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

## Usage

### Uploading Documents

1. Access the web interface at [http://localhost:8000](http://localhost:8000)
2. Click on "Upload New PDF" and select a PDF file
3. The system will process the file, showing progress in real-time
4. Once processed, the document will be available for searching

### Searching Documents

1. Use the search functionality in the web interface
2. Or integrate with Cursor using the MCP protocol

### MCP Integration with Cursor

1. Open Cursor
2. Go to Settings → Cursor Settings → MCP
3. Add a new global MCP server with URL: `http://localhost:7800/mcp`
4. Save the settings
5. Now you can query your PDF knowledge base directly from Cursor

## Troubleshooting

### Connection Issues

- The **web interface** runs on port **8000**: [http://localhost:8000](http://localhost:8000)
- The **MCP server** runs on port **7800**: `http://localhost:7800/mcp`
- Verify neither port is in use by other applications before starting
- Check that the WebSocket connection is working properly
- Ensure your browser supports WebSockets

### Processing Issues

- Check if your PDF contains extractable text (some scanned PDFs may not)
- Ensure the system has sufficient resources (memory and CPU)
- Check the backend logs for detailed error messages

## Project Structure

```
PdfRagMcpServer/
├── backend/               # FastAPI backend
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py        # Main FastAPI application
│   │   ├── database.py    # Database models
│   │   ├── pdf_processor.py # PDF processing logic
│   │   ├── vector_store.py # Vector database interface
│   │   └── websocket.py   # WebSocket handling
│   ├── static/            # Static files for the web interface
│   └── requirements.txt   # Backend dependencies
├── frontend/              # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/    # UI components
│   │   ├── context/       # React context
│   │   ├── pages/         # Page components
│   │   └── App.jsx        # Main application component
│   ├── package.json       # Frontend dependencies
│   └── vite.config.js     # Vite configuration
├── uploads/               # PDF file storage
└── README.md              # This documentation
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
