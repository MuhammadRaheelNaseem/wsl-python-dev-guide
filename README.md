# Changing Python Version and Installing Key Libraries on WSL

This guide explains how to **change the Python version in WSL (Windows Subsystem for Linux)** and install essential Python libraries such as **dlib**, **cmake**, and **face\_recognition**.

---

## Table of Contents

1. [Check Current Python Version](#check-current-python-version)
2. [Remove Existing Python Version (Optional)](#remove-existing-python-version-optional)
3. [Install Dependencies](#install-dependencies)
4. [Install Python from Source](#install-python-from-source)
5. [Set Python 3.9 as Default](#set-python-39-as-default)
6. [Install pip for Python 3.9](#install-pip-for-python-39)
7. [Install dlib, cmake, and face\_recognition](#install-dlib-cmake-and-face_recognition)
8. [Verify Installations](#verify-installations)
9. [Tips and Troubleshooting](#tips-and-troubleshooting)

---

## 1. Check Current Python Version

Open your WSL terminal and check your current Python version:

```bash
python3 --version
```

If it shows **Python 3.12** or any version not compatible with your libraries, you may need to switch to **Python 3.9**.

---

## 2. Remove Existing Python Version (Optional)

If you want to remove an old or incompatible version:

```bash
sudo apt remove python3.12 -y
sudo apt autoremove -y
```

> ⚠️ Note: Removing the system Python may affect system packages. Use caution and avoid removing default system Python used by Ubuntu.

---

## 3. Install Dependencies

To compile Python from source and install libraries like dlib, you need several packages:

```bash
sudo apt update
sudo apt install -y \
    build-essential \
    cmake \
    pkg-config \
    libx11-dev \
    libatlas-base-dev \
    libopenblas-dev \
    liblapack-dev \
    libboost-all-dev \
    python3.9-dev \
    zlib1g-dev \
    libncurses5-dev \
    libgdbm-dev \
    libnss3-dev \
    libssl-dev \
    libreadline-dev \
    libffi-dev \
    curl
```

---

## 4. Install Python from Source (Python 3.9)

1. **Download Python 3.9 source:**

```bash
cd /tmp
curl -O https://www.python.org/ftp/python/3.9.13/Python-3.9.13.tgz
```

2. **Extract the tar file:**

```bash
tar -xvzf Python-3.9.13.tgz
cd Python-3.9.13
```

3. **Compile and install:**

```bash
./configure --enable-optimizations
make -j $(nproc)
sudo make altinstall
```

> ⚠️ Use `make altinstall` to avoid overwriting the system default `python3`.

---

## 5. Set Python 3.9 as Default (Optional)

You can switch Python 3 default version using `update-alternatives`:

```bash
sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.9 2
sudo update-alternatives --config python3
```

Select Python 3.9 from the menu.

---

## 6. Install pip for Python 3.9

```bash
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3.9 get-pip.py
```

Check pip version:

```bash
pip3.9 --version
```

---

## 7. Install dlib, cmake, and face\_recognition

1. **Upgrade pip:**

```bash
python3.9 -m pip install --upgrade pip
```

2. **Install cmake (system package):**

```bash
sudo apt install cmake -y
```

3. **Install dlib:**

```bash
pip3.9 install dlib
```

4. **Install face\_recognition:**

```bash
pip3.9 install face_recognition
```

---

## 8. Verify Installations

Check Python version:

```bash
python3 --version
```

Check dlib version:

```bash
python3 -c "import dlib; print(dlib.__version__)"
```

Check face\_recognition:

```bash
python3 -c "import face_recognition; print('Face Recognition installed successfully!')"
```

---

## 9. Tips and Troubleshooting

* **CMake errors:** Make sure your CMake version is updated:

```bash
cmake --version
sudo apt install cmake
```

* **Python development errors:** Ensure `python3.9-dev` is installed.

* **Compilation issues:** Use `make -j $(nproc)` to utilize all CPU cores and speed up compilation.

* **Virtual Environment (Optional but recommended):**

```bash
python3.9 -m venv myenv
source myenv/bin/activate
pip install --upgrade pip
pip install dlib face_recognition
```

---

✅ **Now you have a fully working Python 3.9 setup on WSL with dlib and face\_recognition ready for development.**

