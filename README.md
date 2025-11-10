# password-strength-analyzer
A Python-based password strength analyzer that evaluates passwords using regex and provides feedback for improvement. Designed for beginners who want to understand password security and basic regular expression usage.





import re

def check_password_strength(password):
    """
    Mengevaluasi kekuatan password berdasarkan kriteria:
    - Panjang minimal 8 karakter
    - Mengandung huruf kecil, besar, angka, dan simbol
    """
    score = 0
    feedback = []

    # Cek panjang
    if len(password) >= 8:
        score += 1
    else:
        feedback.append("Password harus minimal 8 karakter.")

    # Cek huruf kecil
    if re.search(r'[a-z]', password):
        score += 1
    else:
        feedback.append("Tambahkan huruf kecil (a-z).")

    # Cek huruf besar
    if re.search(r'[A-Z]', password):
        score += 1
    else:
        feedback.append("Tambahkan huruf besar (A-Z).")

    # Cek angka
    if re.search(r'\d', password):
        score += 1
    else:
        feedback.append("Tambahkan angka (0-9).")

    # Cek simbol
    if re.search(r'[!@#$%^&*(),.?":{}|<>]', password):
        score += 1
    else:
        feedback.append("Tambahkan simbol (misalnya !@#$%).")

    # Tentukan kekuatan
    if score == 5:
        strength = "Sangat Kuat"
    elif score >= 3:
        strength = "Kuat"
    elif score >= 2:
        strength = "Sedang"
    else:
        strength = "Lemah"

    return strength, feedback

# Fungsi utama
if __name__ == "__main__":
    password = input("Masukkan password untuk diperiksa: ")
    strength, feedback = check_password_strength(password)
    print(f"Kekuatan password: {strength}")
    if feedback:
        print("Saran perbaikan:")
        for item in feedback:
            print(f"- {item}")
