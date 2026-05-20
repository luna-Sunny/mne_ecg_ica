# MNE ECG ICA Detector

自动从 MEG/EEG 数据的 ICA 分解中识别 ECG 成分，并可将 `ECG_ica` 通道保存回原始文件。

## 安装

```bash
pip install git+https://github.com/你的用户名/mne_ecg_ica.git
或者克隆后本地安装：

bash
git clone https://github.com/你的用户名/mne_ecg_ica.git
cd mne_ecg_ica
pip install .
快速使用
命令行
bash
mne-ecg-ica /path/to/your_raw.fif --save
该命令会自动完成滤波、ICA 分解、ECG 成分检测，并将 ECG_ica 通道写回原文件。

Python 脚本
python
import mne
from mne.preprocessing import ICA
from mne_ecg_ica import automated_ecg_component_detection

raw = mne.io.read_raw_fif('sample.fif', preload=True)
raw.filter(1, 40)
picks = mne.pick_types(raw.info, meg=True, ecg=False, eog=False)
ica = ICA(n_components=0.97, method='fastica', random_state=97)
ica.fit(raw, picks=picks)

ecg_idx = automated_ecg_component_detection(ica, raw)
if ecg_idx is not None:
    raw.save('sample.fif', overwrite=True)
    print("ECG_ica channel saved.")
依赖
Python >= 3.8

MNE-Python >= 1.0

NumPy, SciPy, Matplotlib

许可证
MIT