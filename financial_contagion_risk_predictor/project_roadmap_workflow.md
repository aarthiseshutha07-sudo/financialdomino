# Financial Domino: Systemic Risk Prediction & Visualization

## Project Overview
Financial Domino is an early warning system designed to predict and visualize cascading financial risks. By analyzing institutional health, market factors, and inter-entity connections, it identifies vulnerabilities and simulates contagion paths using machine learning and network modeling.

## 1. Technical Stack Recommendations
*   **Frontend**: React.js or Next.js (for performance and SEO), Tailwind CSS (for styling), Lucide React (for iconography).
*   **Data Visualization**: D3.js (for complex network graphs), Recharts or Chart.js (for financial indicator dashboards).
*   **Backend**: Python (FastAPI or Flask) – essential for seamless integration with ML libraries.
*   **Database**: 
    *   PostgreSQL (structured financial data).
    *   Neo4j (Graph database for mapping inter-institution connections).
*   **Machine Learning**: Scikit-learn, XGBoost (risk scoring), NetworkX (contagion simulation).

## 2. Development Roadmap

### Phase 1: Research & Data Engineering (Weeks 1-3)
*   **Data Sourcing**: Identify datasets (SEC filings, market prices, inter-bank lending rates).
*   **ETL Pipeline**: Build scripts to clean and normalize disparate financial data.
*   **Graph Mapping**: Define nodes (institutions) and edges (transactional or ownership links) for the network model.

### Phase 2: Core Engine Development (Weeks 4-7)
*   **Risk Scoring Model**: Develop ML models to calculate individual institutional health scores.
*   **Contagion Simulator**: Implement stress-testing algorithms (e.g., DebtRank) to simulate how a failure at Node A impacts Node B.
*   **API Development**: Create endpoints to serve risk scores and graph structures to the frontend.

### Phase 3: Frontend & Visualization (Weeks 8-10)
*   **Dashboard UI**: Build the main interface for monitoring real-time indicators.
*   **Network Visualization**: Create the interactive "Domino Path" view using D3.js to show risk propagation.
*   **Alert System**: Implement a notification UI for high-risk early warning signs.

### Phase 4: Refinement & Deployment (Weeks 11-12)
*   **Backtesting**: Validate the model against historical data (e.g., 2008 crisis).
*   **Optimization**: Ensure the graph visualization performs smoothly with large datasets.
*   **Cloud Deployment**: Deploy using Docker on AWS/GCP with a focus on data security.

## 3. Detailed Workflow
1.  **Ingestion**: Market and institutional data are pulled into PostgreSQL.
2.  **Processing**: ML models calculate health scores; Graph DB updates entity connections.
3.  **Simulation**: When a user triggers a "stress test," the backend runs contagion simulations.
4.  **Visualization**: The React frontend fetches results and renders the interactive network and risk charts.
5.  **Monitoring**: The system continuously polls for new market data to update early warning status.