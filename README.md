# Evo-1-8K Embedding Processor

A highly optimized, configurable embedding processor for the Evo-1-8K genomic foundation model. This tool processes genomic sequences and generates high-quality embeddings for downstream machine learning tasks.

## Features

- **Ultra-optimized processing**: CUDA graphs, mixed precision, async I/O
- **Configurable paths**: No hardcoded paths - fully portable setup
- **Multi-GPU support**: Efficient parallel processing across multiple GPUs
- **Flexible extraction**: Support for different layers and normalization strategies
- **Memory efficient**: Optimized for large-scale genomic data processing
- **Production ready**: Comprehensive error handling and logging

## Requirements

### Hardware
- NVIDIA GPU with CUDA support (>= 6GB VRAM recommended)
- 16GB+ RAM for large genomes
- SSD storage recommended for optimal I/O performance

### Software
- Python 3.11+
- CUDA 11.8+
- conda/mamba package manager

## Installation

### Option 1: Using conda environment (Recommended)

```bash
# Clone the repository
git clone https://github.com/yourusername/Evo_embedding.git
cd Evo_embedding

# Create and activate conda environment
conda env create -f environment.yml
conda activate evo-amr
```

### Option 2: Using pip

```bash
# Clone the repository
git clone https://github.com/yourusername/Evo_embedding.git
cd Evo_embedding

# Create virtual environment
python -m venv evo_env
source evo_env/bin/activate  # On Windows: evo_env\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install flash-attention (requires CUDA)
pip install flash-attn --no-build-isolation
```

## Configuration

1. **Edit `evo_8/config.yaml`** to set your data paths:

```yaml
# Data paths - customize these for your setup
CENTRAL_CONTIGS: "/path/to/your/sequences/raw/nucleotide"
EMBEDDINGS_DIR: "/path/to/your/embeddings_output"  
CSV_FILE: "/path/to/your/genome_list.csv"

# Model paths (relative to script location - usually no need to change)
MODEL_CONFIG_PATH: "../evo/evo_1_131k_base/config.json"
MODEL_WEIGHTS_PATH: "../evo/evo-1-8k-base"
```

2. **Prepare your data**:
   - Genome sequences: FASTA format, gzipped (`{genome_id}_raw.fna.gz`)
   - Genome list: CSV file with `genome_id` column

## Usage

### Basic Usage

```bash
cd evo_8
python AAA_evo_ultra_fast_fixed.py --limit 10
```

### Advanced Usage

```bash
# Multi-GPU processing
python AAA_evo_ultra_fast_fixed.py --gpu_ids "0,1,2,3" --limit 100

# Custom configuration file
python AAA_evo_ultra_fast_fixed.py --config /path/to/custom/config.yaml

# Override CSV file
python AAA_evo_ultra_fast_fixed.py --csv_file /path/to/different/genomes.csv

# Extract from specific layer with normalization
python AAA_evo_ultra_fast_fixed.py --extract_layer 16 --token_norm l2

# Use final layer output with pooling
python AAA_evo_ultra_fast_fixed.py --extract_final --pool mean

# Memory-conservative settings
python AAA_evo_ultra_fast_fixed.py --batch_size 4 --memory_fraction 0.8
```

### Command Line Options

| Option | Description | Default |
|--------|-------------|---------|
| `--config` | Path to YAML config file | `config.yaml` |
| `--csv_file` | Override CSV file from config | From config |
| `--limit` | Number of genomes to process | All |
| `--gpu_ids` | Comma-separated GPU IDs | Auto-detect |
| `--sequential` | Process sequentially (single GPU) | False |
| `--batch_size` | Batch size for processing | 8 |
| `--extract_final` | Use final RMSNorm output | False |
| `--extract_layer` | Extract from specific layer | 16 |
| `--token_norm` | Token normalization (none/l2/ln) | l2 |
| `--pool` | Pooling strategy (none/mean/max/meanmax) | none |

## Directory Structure

```
Evo_embedding/
├── README.md                 # This file
├── environment.yml          # Conda environment specification
├── requirements.txt         # Pip requirements
├── .gitignore              # Git ignore rules
├── evo_8/                  # Main processing code
│   ├── AAA_evo_ultra_fast_fixed.py  # Main processor script
│   ├── config.yaml         # Configuration file
│   ├── README.md          # Detailed usage instructions
│   ├── rotary_wrapper.py  # Rotary position encoding wrapper
│   └── data/              # Sample data and utilities
└── evo/                   # Model files
    ├── evo-1-8k-base/     # Model weights
    └── evo_1_131k_base/   # Model code and config
```

## Configuration Options

### Processing Parameters
- `CHUNK_SIZE`: Sequence chunk size (default: 4000)
- `BATCH_SIZE`: Processing batch size (default: 8) 
- `MAX_GENOME_SIZE_MB`: Skip genomes larger than this (default: 1200)

### Memory Settings
- `MEMORY_FRACTION`: GPU memory fraction to use (default: 0.92)
- `MIN_FREE_MEMORY_GB`: Minimum free memory required (default: 6.0)

### Optimization Flags
- `USE_CUDA_GRAPHS`: Enable CUDA graphs (default: false)
- `USE_MIXED_PRECISION`: Enable mixed precision (default: true)
- `USE_BFLOAT16`: Use bfloat16 precision (default: true)

## Output Format

The processor generates HDF5 files with the following structure:

```
{genome_id}.h5
├── /embeddings          # Shape: [n_tokens, hidden_dim] or [n_windows, hidden_dim]
└── attributes:
    ├── genome_id         # Genome identifier
    ├── total_tokens      # Number of tokens processed
    ├── hidden_dim        # Embedding dimension
    ├── sequence_length   # Original sequence length
    └── complete          # Processing completion flag
```

## Troubleshooting

### Common Issues

1. **CUDA out of memory**
   ```bash
   # Reduce batch size and memory fraction
   python AAA_evo_ultra_fast_fixed.py --batch_size 4 --memory_fraction 0.7
   ```

2. **Config file not found**
   ```bash
   # Create config.yaml from template or specify custom path
   python AAA_evo_ultra_fast_fixed.py --config /path/to/config.yaml
   ```

3. **Flash attention installation issues**
   ```bash
   # Install without build isolation
   pip install flash-attn --no-build-isolation
   # Or use conda version
   conda install -c pytorch flash-attn
   ```

4. **Model files not found**
   ```bash
   # Check that model paths in config.yaml are correct
   # Paths should be relative to the evo_8/ directory
   ```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Citation

If you use this code in your research, please cite:

```bibtex
@software{evo_embedding_processor,
  title={Evo-1-8K Embedding Processor},
  author={Your Name},
  year={2025},
  url={https://github.com/yourusername/Evo_embedding}
}
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Evo Foundation Model](https://github.com/evo-design/evo) for the base model
- Together AI for model development and distribution
- Flash Attention team for efficient attention implementation

## Support

For issues and questions:
- Bug reports: [GitHub Issues](https://github.com/yourusername/Evo_embedding/issues)
- Discussions: [GitHub Discussions](https://github.com/yourusername/Evo_embedding/discussions)
- Email: ht2666@columbia.edu