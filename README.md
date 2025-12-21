# Log-Classification
## Setup Instructions

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the FastAPI Server**:
   To start the server, use the following command:
    ```bash
   uvicorn server:app --reload
   ```
Once the server is running, you can access the API at:
   - `http://127.0.0.1:8000/` (Main endpoint)

## Usage

Upload a CSV file containing logs to the FastAPI endpoint for classification. Ensure the file has the following columns:
- `source`
- `log_message`

The output will be a CSV file with an additional column `target_label`, which represents the classified label for each log entry.
   
