Welcome to the GPU-Registry-dApp wiki!



GPU-Registry-dApp Developer Documentation


🚀 Overview

GPU-Registry-dApp is a decentralized application built on the Sui Blockchain, designed for managing GPU resources and tracking model executions. It allows users to:

    Register GPUs with detailed specifications.

    Track model executions associated with specific GPUs.

    Transfer GPU ownership securely.

    Monitor execution history and statistics.

📦 Smart Contracts
📁 Modules
1. gpu_registry::gpu_registry

Struct: GPU

    id: Unique identifier (UID)

    model: GPU model name (e.g., "RTX 4090")

    memory: VRAM in GB

    cuda_cores: Number of CUDA cores

    memory_bandwidth: Memory bandwidth in GB/s

    compute_capability: CUDA compute capability (e.g., "8.9")

    owner: Address of the GPU owner

    is_available: Availability status

    registration_timestamp: Timestamp of registration

Functions:

    register_gpu(): Register a new GPU.

    update_gpu_availability(): Toggle GPU availability.

    get_gpu_details(): Retrieve GPU details.

    transfer_gpu_ownership(): Transfer ownership to another address.

2. model_execution::model_execution

Struct: ModelExecution

    id: Unique identifier (UID)

    model_hash: Unique hash of the ML model

    gpu_id: Reference to the GPU used

    execution_timestamp: Start time of execution

    duration_ms: Execution duration in milliseconds

    status: Current status (pending/running/completed/failed)

    executor: Address of the user who initiated the execution

    input_size: Size of input data in bytes

    output_size: Size of output data in bytes

Functions:

    create_execution(): Initialize a new model execution.

    update_execution_status(): Update the status of an execution.

    get_execution_details(): Retrieve details of a specific execution.

    get_executions_by_gpu(): List executions associated with a GPU.

    get_executions_by_model(): List executions associated with a model.

Events:

    GPURegistered: Emitted when a GPU is registered.

    GPUAvailabilityChanged: Emitted when GPU availability changes.

    ExecutionCreated: Emitted when a model execution is created.

    ExecutionCompleted: Emitted upon completion of a model execution.

🖥️ Frontend Setup
🛠️ Technologies Used

    Framework: Next.js 13+

    Language: TypeScript

    Styling: Tailwind CSS

    Blockchain Interaction: @mysten/sui.js

    State Management: React Query

    Data Visualization: Chart.js

    Wallet Integration: Sui Wallet / Suiet

📄 Pages & Components

    GPU Registry Dashboard

        List all registered GPUs.

        Filter by specifications, owner, and availability.

        View detailed GPU information.

    Add GPU Form

        Input fields for GPU specifications.

        Real-time validation.

        Submit transaction to the blockchain.

    Model Execution Interface

        Select available GPU.

        Input model hash.

        Start and monitor execution.

    Execution History

        Table view of all executions.

        Filter by GPU, model hash, and status.

        Sort by timestamp and duration.

    User Profile

        Display wallet address.

        List owned GPUs.

        Show execution statistics.

⚙️ Setup Instructions

    Clone the Repository

git clone https://github.com/maneeshmadhusudhanan/GPU-Registry-dApp.git
cd GPU-Registry-dApp

Install Dependencies

npm install

Run the Development Server

    npm run dev

    Connect Wallet

        Open the application in your browser.

        Connect using Sui Wallet or Suiet.

        Ensure you're on the Sui Devnet/Testnet.

🏗️ Architecture Diagram

Please replace the above path with the actual path to your architecture diagram image.
🔗 Useful Links

    GitHub Repository: https://github.com/maneeshmadhusudhanan/GPU-Registry-dApp

    LinkedIn: https://www.linkedin.com/in/maneesh-madhusudhanan-50967a132/

    YouTube Channel: https://www.youtube.com/@Maneeshroks

📧 Contact

For any queries or support, feel free to reach out:

    Email: maneeshroks@gmail.com