Persian QA Model - Fine-Tuned LLaMA with LoRA
This repository contains the implementation and training code for a Persian Question-Answering (QA) model fine-tuned using LoRA (Low-Rank Adaptation) on a Persian QA dataset. The model is based on LLaMA-3.2-1B, a large language model, and uses the Hugging Face Transformers and PEFT (Parameter-Efficient Fine-Tuning) libraries.

Project Overview
This project aims to create a Persian QA model capable of answering questions based on a given context. The fine-tuning process uses the LoRA method to reduce the computational requirements of training large models while maintaining performance.

Features
Fine-tuned meta-llama/Llama-3.2-1B model for Persian QA
LoRA applied for efficient parameter tuning
Custom Persian prompts for QA tasks
ROUGE metrics computation for validation
Integration with Hugging Face libraries for easy model training and evaluation
Requirements
Make sure you have the following dependencies installed:

Python 3.8+
Hugging Face Transformers: pip install transformers
PEFT Library: pip install peft
Evaluate Library: pip install evaluate
Pandas: pip install pandas
PyTorch (with GPU support): pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
Installation
Clone the repository:

bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
Install dependencies:

bash
pip install -r requirements.txt
Dataset
The Persian QA dataset is loaded from Hugging Face Datasets. Ensure your dataset is in Parquet format with the following columns:

context: The text context in Persian
question: The question in Persian
answer: The expected answer in Persian
Example row:

context	question	answer
احسان علیخانی (زادهٔ ۱۵ آبان ۱۳۶۱ در تهران) تهیه‌کننده، مجری تلویزیونی، دستیار کارگردان …	اولین برنامه زنده‌ای که احسان علیخانی اجرا کرده است در چه سالی بود؟	۱۳۸۰
Training
1. Fine-Tune the Model
You can fine-tune the model by running the train_model.ipynb notebook:

bash
jupyter notebook train_model.ipynb
Training is done using LoRA for parameter-efficient tuning, which reduces memory consumption and computational requirements. The training script is configured with the following hyperparameters:

Model: meta-llama/Llama-3.2-1B
Training epochs: 3
Batch size: 1 per device
Gradient accumulation steps: 16
Learning rate: 2e-4
Evaluation strategy: No evaluation during training to avoid OOM errors
FP16: Enabled for lower memory consumption
After training, the fine-tuned model is saved to the directory ./llama-persian-qa-lora-final.

2. Evaluate the Model
You can evaluate the model after training using the evaluate_model.ipynb notebook:

bash
jupyter notebook evaluate_model.ipynb
This notebook performs the following:

Loads the fine-tuned model from the saved path
Tests the model on one random sample from the training set or validation set
Computes ROUGE scores on a small subset of the training/validation data
Displays the model’s output alongside the original target for manual inspection
Example Output
Input:
makefile
سوال: اولین برنامه زنده‌ای که احسان علیخانی اجرا کرده است در چه سالی بود؟

متن: احسان علیخانی (زادهٔ ۱۵ آبان ۱۳۶۱ در تهران) تهیه‌کننده، مجری تلویزیونی، دستیار کارگردان و کارگردان اهل ایران است. او فارغ‌التحصیل رشتهٔ مدیریت بازرگانی از دانشگاه تهران است. نخستین برنامهٔ زنده‌ای که به عنوان مجری فعالیت کرده‌است در سال ۱۳۸۰ بوده‌است. او اجراهای برنامه‌هایی مانند صبح آمد، ماه عسل، سه ستاره، بهار نارنج، عصر جدید و… را برعهده داشته‌است. نخستین بار در برنامه تلویزیونی «پسرهای ایرونی» به عنوان مجری، جلوی دوربین رفت و پس از اجرای برنامه «جزر و مد» با برنامهٔ ماه عسل یک چهره شد. وی در حال حاضر فعالیت خود را در تلویزیون به عنوان کارگردان، تهیه‌کننده و مجری یک برنامهٔ استعدادیابی به نام عصر جدید ادامه می‌دهد که تاکنون دو فصل از آن ساخته و پخش شده‌است.او در سریال پرونده‌های مجهول به کارگردانی جمال شورجه هم کار بازیگری را برعهده داشت و هم دستیار کارگردان بود.  می‌گوید نقش خیلی بدی داشتم و به عنوان مواد فروش پارک، نقش اول‌های سریال را معتاد می‌کردم.
Model Output:
۱۳۸۰
Project Structure
mipsasm
├── train_model.ipynb          # Notebook for fine-tuning the model
├── evaluate_model.ipynb       # Notebook for evaluation and testing
├── llama-persian-qa-lora-final/ # Directory containing the saved fine-tuned model
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation
Future Improvements
To improve the model’s performance:

Use a better base model: Consider a model pre-trained for Persian language tasks, such as HooshvareLab/bert-fa-base-uncased.
Optimize LoRA settings: Increase r (LoRA rank) to 32 or higher, and test different combinations of other hyperparameters (e.g., learning rate, batch size).
Improve dataset quality: Ensure the dataset contains diverse examples, well-formatted prompts, and high-quality Persian text.
Increase training epochs: Three epochs may not be sufficient for a meaningful fine-tuning on your dataset.
License

You can save this content as a file named README.md and upload it to your GitHub repository. Let me know if you’d like help with any additional content or restructuring!





