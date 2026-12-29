## Install pytorch
```
cd C:\Users\mohan\git\
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\.venv-xpu\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/xpu
```

## Validate if XPU is working with pytorch
```
.\.venv-xpu\Scripts\Activate.ps1
python -c "import torch; assert torch.xpu.is_available(), 'XPU unavailable'; d = torch.device('xpu'); a = torch.randn(1024, 1024, device=d); b = torch.randn(1024, 1024, device=d); c = (a @ b).sum(); c.backward() if a.requires_grad else None; torch.xpu.synchronize(); print('Device:', torch.xpu.get_device_name(0)); print('Tensor device:', c.device); print('Allocated MB:', round(torch.xpu.memory_allocated() / 1024**2, 2))"
```

## Tutorial
1. [PyTorch in 1 Hour-
Zachary Huang](https://www.youtube.com/watch?v=r1bquDz5GGA)
2. [https://learning.oreilly.com/library/view/build-a-large/9781633437166/](https://dl.tehrandata.org/book/Build-a-large-language-models.pdf)
3. [Introduction to Pytourch](https://sebastianraschka.com/teaching/pytorch-1h/)
