import tkinter as tk
from tkinter import messagebox

def calculate_square():
    try:
        n = float(entry_n.get())
        result = n ** 2
        messagebox.showinfo("Результат", f"Квадрат числа {n} дорівнює {result}")
    except ValueError:
        messagebox.showerror("Помилка", "Будь ласка, введіть коректне число!")

root = tk.Tk()
root.title("Калькулятор квадрата")
root.geometry("300x150")

label = tk.Label(root, text="Введіть число N:")
label.pack(pady=10)

entry_n = tk.Entry(root)
entry_n.pack(pady=5)

button = tk.Button(root, text="Обчислити квадрат", command=calculate_square)
button.pack(pady=10)

root.mainloop()
