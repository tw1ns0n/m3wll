import math

def show_menu():
    print("\n" + "="*40)
    print("РАСШИРЕННЫЙ КАЛЬКУЛЯТОР")
    print("="*40)
    print("1. Сложение (+)")
    print("2. Вычитание (-)")
    print("3. Умножение (*)")
    print("4. Деление (/)")
    print("5. Возведение в степень (^)")
    print("6. Квадратный корень (√)")
    print("7. Процент от числа (%)")
    print("8. Факториал (!)")
    print("9. Выход")
    print("="*40)

def factorial(n):
    if n < 0:
        return "Ошибка: Факториал отрицательного числа не определен"
    if n == 0 or n == 1:
        return 1
    result = 1
    for i in range(2, int(n) + 1):
        result *= i
    return result

def calculator_advanced():
    while True:
        show_menu()
        choice = input("Выберите операцию (1-9): ")
        
        if choice == '9':
            print("До свидания!")
            break
        
        try:
            if choice == '1':  # Сложение
                a = float(input("Первое число: "))
                b = float(input("Второе число: "))
                print(f"{a} + {b} = {a + b}")
                
            elif choice == '2':  # Вычитание
                a = float(input("Первое число: "))
                b = float(input("Второе число: "))
                print(f"{a} - {b} = {a - b}")
                
            elif choice == '3':  # Умножение
                a = float(input("Первое число: "))
                b = float(input("Второе число: "))
                print(f"{a} × {b} = {a * b}")
                
            elif choice == '4':  # Деление
                a = float(input("Делимое: "))
                b = float(input("Делитель: "))
                if b == 0:
                    print("Ошибка: Деление на ноль!")
                else:
                    print(f"{a} ÷ {b} = {a / b}")
                    
            elif choice == '5':  # Степень
                base = float(input("Основание: "))
                exponent = float(input("Показатель степени: "))
                print(f"{base}^{exponent} = {base ** exponent}")
                
            elif choice == '6':  # Корень
                num = float(input("Число: "))
                if num < 0:
                    print("Ошибка: Квадратный корень из отрицательного числа!")
                else:
                    print(f"√{num} = {math.sqrt(num)}")
                    
            elif choice == '7':  # Процент
                num = float(input("Число: "))
                percent = float(input("Процент: "))
                result = num * percent / 100
                print(f"{percent}% от {num} = {result}")
                
            elif choice == '8':  # Факториал
                num = int(input("Целое число: "))
                print(f"{num}! = {factorial(num)}")
                
            else:
                print("Неверный выбор! Попробуйте снова.")
                
        except ValueError:
            print("Ошибка: Пожалуйста, введите корректные числа!")
        except Exception as e:
            print(f"Произошла ошибка: {e}")

if __name__ == "__main__":
    calculator_advanced()
