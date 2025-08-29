# Knowledge Graphs Project

This project demonstrates the creation and analysis of knowledge graphs using Neo4j and OpenAI for mathematical concept extraction and relationship mapping.

## Knowledge Graph Visualization

![Knowledge Graph](kg.jpeg)

The image above shows the knowledge graph generated from mathematical concepts, displaying the relationships between various mathematical entities such as vector spaces, linear independence, and algebraic structures.

## Features

- **Text Processing**: Automated extraction of mathematical concepts from text documents
- **Knowledge Graph Construction**: Building structured knowledge graphs using Neo4j
- **AI-Powered Analysis**: Using OpenAI's GPT models for concept extraction and relationship identification
- **Graph Visualization**: Visual representation of mathematical concept relationships
- **Cypher Querying**: Natural language to Cypher query translation for graph exploration

## Technologies Used

- **Neo4j**: Graph database for storing and querying knowledge graphs
- **OpenAI API**: For natural language processing and concept extraction
- **LangChain**: Framework for LLM applications and Neo4j integration
- **Python**: Core programming language
- **Jupyter Notebooks**: Interactive development and analysis

## Setup

1. **Install Dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

2. **Environment Variables**:
   Set up your API keys and database credentials:

   ```bash
   export OPENAI_API_KEY="your_openai_api_key"
   ```

3. **Neo4j Configuration**:
   Update the Neo4j connection details in the notebook:
   - URI: Your Neo4j Aura database URI
   - Username: Your database username
   - Password: Your database password

## Usage

The main workflow is implemented in `KG.ipynb` and includes:

1. **Text Preprocessing**: Loading and splitting mathematical text content
2. **Concept Extraction**: Using AI to identify mathematical concepts and relationships
3. **Graph Construction**: Building the knowledge graph in Neo4j
4. **Entity Merging**: Consolidating similar concepts to avoid duplicates
5. **Querying**: Using natural language to query the knowledge graph

## Project Structure

```
├── KG.ipynb           # Main Jupyter notebook with the complete workflow
├── kg.jpeg            # Knowledge graph visualization
├── requirements.txt   # Python dependencies
├── .gitignore        # Git ignore file
└── README.md         # This file
```

## Key Components

### Mathematical Concept Extraction

The system uses a specialized prompt to extract only general, reusable mathematical concepts while avoiding:

- Variable names or specific symbols
- Specific expressions or calculations
- Exercise-specific content
- Redundant translations

### Knowledge Graph Schema

The graph consists of:

- **Nodes**: Mathematical concepts (e.g., "Espaço Vetorial", "Subespaço", "Corpo")
- **Relationships**: Conceptual connections (e.g., "É_UM", "USA", "TEM")

### Natural Language Querying

The system supports natural language queries that are automatically translated to Cypher queries for graph exploration.
