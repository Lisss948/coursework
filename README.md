# -*- coding: utf-8 -*-
"""
Подсистема автоматизации взаиморасчетов с контрагентами.
Версия 2.0 — улучшенный консольный интерфейс.
"""

import sqlite3
import os
from datetime import datetime

# ============================================================
# ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ ДЛЯ ОФОРМЛЕНИЯ ВЫВОДА
# ============================================================

# ANSI-коды для цветного вывода в терминале
class Colors:
    GREEN = '\033[92m'    # Дебиторка (должны нам) — хорошо
    RED = '\033[91m'      # Кредиторка (мы должны) — внимание
    YELLOW = '\033[93m'   # Предупреждения
    CYAN = '\033[96m'     # Заголовки
    RESET = '\033[0m'     # Сброс цвета
    BOLD = '\033[1m'      # Жирный шрифт


def clear_screen():
    """Очищает консоль (работает и в Windows, и в Unix-системах)."""
    os.system('cls' if os.name == 'nt' else 'clear')


def print_colored(text, color=Colors.RESET, bold=False):
    """Выводит текст в консоль с заданным цветом и (опционально) жирным шрифтом."""
    prefix = Colors.BOLD if bold else ""
    print(f"{prefix}{color}{text}{Colors.RESET}")


def format_balance(amount):
    """
    Форматирует сумму сальдо с цветом и текстовой подсказкой.
    Если > 0 — зелёный (дебиторка, должны нам).
    Если < 0 — красный (кредиторка, мы должны).
    """
    if amount > 0:
        return f"{Colors.GREEN}+{amount:,.2f} руб. (Долг нам){Colors.RESET}"
    elif amount < 0:
        return f"{Colors.RED}{amount:,.2f} руб. (Наш долг){Colors.RESET}"
    else:
        return f"{amount:,.2f} руб. (Ноль)"


def input_positive_float(prompt):
    """
    Запрашивает у пользователя положительное число.
    Зацикливается, пока не будет введено корректное значение.
    Возвращает float.
    """
    while True:
        user_input = input(prompt).strip()
        # Проверка на пустой ввод
        if not user_input:
            print_colored("Ошибка: значение не может быть пустым!", Colors.RED)
            continue
        try:
            value = float(user_input)
            # Сумма должна быть строго положительной
            if value <= 0:
                print_colored("Ошибка: сумма должна быть больше нуля!", Colors.RED)
                continue
            return value  # Возвращаем число, выходим из цикла
        except ValueError:
            print_colored("Ошибка: введите корректное число!", Colors.RED)


def input_date(prompt):
    """
    Запрашивает дату в формате ГГГГ-ММ-ДД, проверяет корректность.
    Возвращает строку в ISO-формате.
    """
    while True:
        user_input = input(prompt).strip()
        # Если пользователь нажал Enter, ставим сегодняшнюю дату
        if not user_input:
            return datetime.now().strftime("%Y-%m-%d")
        try:
            # Попытка распарсить дату
            datetime.strptime(user_input, "%Y-%m-%d")
            return user_input  # Дата валидна, возвращаем
        except ValueError:
            print_colored("Ошибка: введите дату в формате ГГГГ-ММ-ДД!", Colors.RED)


# ============================================================
# ОСНОВНОЙ КЛАСС ПОДСИСТЕМЫ
# ============================================================

class SettlementSystem:
    """
    Класс для работы с БД взаиморасчётов.
    Инкапсулирует всю логику создания таблиц, CRUD-операций и отчётов.
    """

    def __init__(self, db_name="settlements.db"):
        """
        Конструктор. При создании объекта:
        - устанавливается соединение с SQLite (файл db_name);
        - включается поддержка внешних ключей (PRAGMA foreign_keys = ON);
        - вызывается метод создания таблиц, если их ещё нет.
        """
        self.conn = sqlite3.connect(db_name)
        # Включаем проверку внешних ключей (по умолчанию в SQLite выключена)
        self.conn.execute("PRAGMA foreign_keys = ON")
        self.create_tables()  # Сразу создаём структуру

    # ----------------------------------------------------------
    # СОЗДАНИЕ СТРУКТУРЫ БД
    # ----------------------------------------------------------
    def create_tables(self):
        """Создаёт таблицы Contractors и Operations, если они ещё не существуют."""
        cursor = self.conn.cursor()

        # Таблица контрагентов
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS Contractors (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                inn TEXT UNIQUE,
                phone TEXT,
                created_at TEXT DEFAULT (datetime('now','localtime'))
            )
        ''')

        # Таблица операций (проводок)
        # debit  — сумма, увеличивающая НАШ долг (мы заплатили / мы должны)
        # credit — сумма, увеличивающая ДОЛГ КОНТРАГЕНТА (нам заплатили / нам должны)
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS Operations (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                contractor_id INTEGER NOT NULL,
                date TEXT NOT NULL,
                doc_number TEXT,
                debit REAL DEFAULT 0.0,
                credit REAL DEFAULT 0.0,
                description TEXT,
                FOREIGN KEY (contractor_id) REFERENCES Contractors(id) ON DELETE CASCADE
            )
        ''')
        self.conn.commit()  # Фиксируем изменения

    # ----------------------------------------------------------
    # РАБОТА С КОНТРАГЕНТАМИ
    # ----------------------------------------------------------
    def add_contractor(self, name, inn, phone=""):
        """
        Добавляет нового контрагента.
        Возвращает текст с результатом операции.
        """
        cursor = self.conn.cursor()
        # Убираем пробелы по краям
        name = name.strip()
        inn = inn.strip()
        # Проверка: имя и ИНН обязательны
        if not name or not inn:
            return "Ошибка: Наименование и ИНН обязательны!"
        try:
            cursor.execute(
                "INSERT INTO Contractors (name, inn, phone) VALUES (?, ?, ?)",
                (name, inn, phone)
            )
            self.conn.commit()
            return f"✓ Контрагент '{name}' (ИНН: {inn}) успешно добавлен."
        except sqlite3.IntegrityError:
            # Срабатывает, если ИНН уже есть в таблице (ограничение UNIQUE)
            return f"Ошибка: Контрагент с ИНН {inn} уже существует!"

    def list_contractors(self):
        """
        Выводит в консоль таблицу всех контрагентов.
        Для каждого показывает ID, название, ИНН, телефон и текущее сальдо (с цветом).
        """
        cursor = self.conn.cursor()
        cursor.execute("SELECT id, name, inn, phone FROM Contractors ORDER BY name")
        contractors = cursor.fetchall()

        if not contractors:
            print_colored("Список контрагентов пуст.", Colors.YELLOW)
            return

        # Заголовок таблицы
        print_colored("="*90, Colors.CYAN)
        print_colored("  ID | Наименование                | ИНН         | Телефон     | Текущее сальдо", Colors.CYAN, bold=True)
        print_colored("="*90, Colors.CYAN)

        for con in contractors:
            cid, name, inn, phone = con
            phone = phone or "—"  # Если телефон не указан, показываем прочерк
            balance = self.get_balance(cid)  # Вычисляем сальдо
            # Форматируем строку с фиксированной шириной колонок
            print(f" {cid:>4} | {name:<27.27s} | {inn:<11.11s} | {phone:<11.11s} | {format_balance(balance)}")

        print_colored("="*90, Colors.CYAN)

    def delete_contractor(self, contractor_id):
        """
        Удаляет контрагента по ID (каскадно удалятся и все его операции).
        """
        cursor = self.conn.cursor()
        # Сначала проверяем, есть ли такой контрагент
        cursor.execute("SELECT name FROM Contractors WHERE id = ?", (contractor_id,))
        row = cursor.fetchone()
        if not row:
            return f"Ошибка: Контрагент с ID {contractor_id} не найден."
        name = row[0]
        cursor.execute("DELETE FROM Contractors WHERE id = ?", (contractor_id,))
        self.conn.commit()
        return f"✓ Контрагент '{name}' удалён вместе со всеми операциями."

    # ----------------------------------------------------------
    # РАБОТА С ОПЕРАЦИЯМИ
    # ----------------------------------------------------------
    def add_operation(self, contractor_id, doc_number, debit, credit, desc="", date=None):
        """
        Добавляет новую операцию (проводку).
        Если дата не передана, ставится текущая.
        Возвращает сальдо после операции.

        ЛОГИКА ПОЛЕЙ:
        - debit:  деньги ушли от нас (или появился наш долг). Сальдо уменьшается.
        - credit: деньги пришли к нам (или появился долг контрагента). Сальдо увеличивается.
        """
        if date is None:
            date = datetime.now().strftime("%Y-%m-%d")  # Дата сегодня
        cursor = self.conn.cursor()
        cursor.execute(
            "INSERT INTO Operations (contractor_id, date, doc_number, debit, credit, description) VALUES (?, ?, ?, ?, ?, ?)",
            (contractor_id, date, doc_number, debit, credit, desc)
        )
        self.conn.commit()
        # Возвращаем сальдо после добавления
        return self.get_balance(contractor_id)

    def get_operations(self, contractor_id, limit=20):
        """
        Возвращает список последних операций контрагента (лимит = 20).
        """
        cursor = self.conn.cursor()
        cursor.execute(
            """SELECT date, doc_number, debit, credit, description 
               FROM Operations 
               WHERE contractor_id = ? 
               ORDER BY date DESC, id DESC 
               LIMIT ?""",
            (contractor_id, limit)
        )
        return cursor.fetchall()

    # ----------------------------------------------------------
    # РАСЧЁТ САЛЬДО И АКТ СВЕРКИ
    # ----------------------------------------------------------
    def get_balance(self, contractor_id):
        """
        Расчёт сальдо по формуле: СУММА(credit) - СУММА(debit).
        > 0 — контрагент должен нам (дебиторка).
        < 0 — мы должны контрагенту (кредиторка).
        """
        cursor = self.conn.cursor()
        cursor.execute(
            "SELECT COALESCE(SUM(credit), 0), COALESCE(SUM(debit), 0) FROM Operations WHERE contractor_id = ?",
            (contractor_id,)
        )
        total_credit, total_debit = cursor.fetchone()
        # COALESCE заменяет NULL на 0, если операций ещё не было
        return total_credit - total_debit

    def show_history(self, contractor_id):
        """
        Выводит в консоль историю операций и итоговое сальдо.
        """
        ops = self.get_operations(contractor_id)

        # Получаем имя контрагента
        cursor = self.conn.cursor()
        cursor.execute("SELECT name FROM Contractors WHERE id = ?", (contractor_id,))
        name_row = cursor.fetchone()
        if not name_row:
            print_colored("Контрагент не найден.", Colors.RED)
            return
        name = name_row[0]

        print_colored(f"\nИстория операций: {name}", Colors.CYAN, bold=True)
        print_colored("-"*80, Colors.CYAN)
        if not ops:
            print_colored("Операций пока нет.", Colors.YELLOW)
        else:
            # Шапка таблицы
            print(f"  {'Дата':<12s} | {'Документ':<12s} | {'Наш долг (дебет)':<18s} | {'Долг нам (кредит)':<18s} | Описание")
            print("-"*80)
            running_balance = 0  # Будем считать накопительное сальдо
            for op in ops:
                date, doc, debit, credit, desc = op
                doc = doc or "—"
                desc = desc or "—"
                running_balance += (credit - debit)
                bal_str = format_balance(running_balance)
                print(f"  {date:<12s} | {doc:<12.12s} | {debit:>16,.2f} | {credit:>16,.2f} | {desc:<20.20s}")
            print("-"*80)

        balance = self.get_balance(contractor_id)
        print_colored(f"Текущее сальдо: {format_balance(balance)}", Colors.BOLD)

    def get_act_of_reconciliation(self, contractor_id, start_date, end_date):
        """
        Формирует и выводит акт сверки за указанный период.
        """
        cursor = self.conn.cursor()
        # Имя контрагента
        cursor.execute("SELECT name FROM Contractors WHERE id = ?", (contractor_id,))
        name = cursor.fetchone()
        if not name:
            print_colored("Контрагент не найден.", Colors.RED)
            return
        name = name[0]

        # Сальдо на начало периода
        cursor.execute(
            "SELECT COALESCE(SUM(credit), 0) - COALESCE(SUM(debit), 0) FROM Operations WHERE contractor_id = ? AND date < ?",
            (contractor_id, start_date)
        )
        start_balance = cursor.fetchone()[0]

        # Обороты за период
        cursor.execute(
            """SELECT date, doc_number, debit, credit, description 
               FROM Operations 
               WHERE contractor_id = ? AND date BETWEEN ? AND ? 
               ORDER BY date""",
            (contractor_id, start_date, end_date)
        )
        operations = cursor.fetchall()

        # Расчёт конечного сальдо
        end_debit = sum(op[2] for op in operations)
        end_credit = sum(op[3] for op in operations)
        end_balance = start_balance + (end_credit - end_debit)

        # --- ВЫВОД АКТА В КОНСОЛЬ ---
        print_colored("\n" + "="*80, Colors.CYAN)
        print_colored("                      АКТ СВЕРКИ ВЗАИМОРАСЧЁТОВ", Colors.BOLD)
        print_colored("="*80, Colors.CYAN)
        print(f"Контрагент: {name}")
        print(f"Период: с {start_date} по {end_date}")
        print_colored("-"*80, Colors.CYAN)
        print_colored(f"Сальдо на начало периода: {format_balance(start_balance)}", Colors.YELLOW)
        print_colored("-"*80, Colors.CYAN)

        if operations:
            print(f"  {'Дата':<12s} | {'Документ':<12s} | {'Дебет':>14s} | {'Кредит':>14s} | Описание")
            print("-"*80)
            for op in operations:
                date, doc, debit, credit, desc = op
                doc = doc or "—"
                desc = desc or "—"
                print(f"  {date:<12s} | {doc:<12.12s} | {debit:>14,.2f} | {credit:>14,.2f} | {desc:<20.20s}")
            print("-"*80)

        print(f"Обороты за период: Дебет {end_debit:,.2f} руб. | Кредит {end_credit:,.2f} руб.")
        print_colored(f"Сальдо на конец периода: {format_balance(end_balance)}", Colors.BOLD)
        print_colored("="*80, Colors.CYAN)

    # ----------------------------------------------------------
    # СЛУЖЕБНЫЕ МЕТОДЫ
    # ----------------------------------------------------------
    def close(self):
        """Закрывает соединение с БД."""
        self.conn.close()

    def get_contractor_name(self, contractor_id):
        """Возвращает имя контрагента по ID (или None)."""
        cursor = self.conn.cursor()
        cursor.execute("SELECT name FROM Contractors WHERE id = ?", (contractor_id,))
        row = cursor.fetchone()
        return row[0] if row else None


# ============================================================
# ИНТЕРФЕЙС ПОЛЬЗОВАТЕЛЯ (КОНСОЛЬНОЕ МЕНЮ)
# ============================================================

def main_menu():
    """Главная функция, запускающая бесконечный цикл меню."""
    # Создаём объект системы. Файл БД: settlements.db (появится в папке со скриптом)
    system = SettlementSystem("settlements.db")

    # Словарь для отображения вариантов меню
    menu_options = {
        "1": "Список контрагентов",
        "2": "Добавить контрагента",
        "3": "Удалить контрагента",
        "4": "Добавить операцию (Отгрузка / Оплата)",
        "5": "История операций контрагента",
        "6": "Сформировать акт сверки",
        "0": "Выход"
    }

    while True:
        clear_screen()
        # Шапка программы
        print_colored("="*50, Colors.CYAN)
        print_colored("   ПОДСИСТЕМА ВЗАИМОРАСЧЁТОВ ", Colors.BOLD)
        print_colored("="*50, Colors.CYAN)

        # Вывод пунктов меню
        for key, value in menu_options.items():
            print(f"  [{key}] {value}")

        choice = input("\nВыберите действие: ").strip()

        # ---------- 1. Список контрагентов ----------
        if choice == "1":
            clear_screen()
            system.list_contractors()

        # ---------- 2. Добавить контрагента ----------
        elif choice == "2":
            clear_screen()
            print_colored("=== ДОБАВЛЕНИЕ КОНТРАГЕНТА ===", Colors.CYAN, bold=True)
            name = input("Наименование: ").strip()
            inn = input("ИНН (10 или 12 цифр): ").strip()
            phone = input("Телефон (необязательно): ").strip()
            result = system.add_contractor(name, inn, phone)
            # Выводим результат зелёным, если успех, красным — если ошибка
            color = Colors.GREEN if result.startswith("✓") else Colors.RED
            print_colored(f"\n{result}", color)

        # ---------- 3. Удалить контрагента ----------
        elif choice == "3":
            clear_screen()
            system.list_contractors()
            print_colored("\n=== УДАЛЕНИЕ КОНТРАГЕНТА ===", Colors.YELLOW, bold=True)
            print_colored("ВНИМАНИЕ: все операции контрагента также будут удалены!", Colors.RED)
            try:
                cid = int(input("Введите ID контрагента для удаления (0 — отмена): "))
                if cid == 0:
                    print_colored("Удаление отменено.", Colors.YELLOW)
                else:
                    result = system.delete_contractor(cid)
                    color = Colors.GREEN if result.startswith("✓") else Colors.RED
                    print_colored(f"\n{result}", color)
            except ValueError:
                print_colored("Ошибка: введите числовой ID!", Colors.RED)

        # ---------- 4. Добавить операцию ----------
        elif choice == "4":
            clear_screen()
            system.list_contractors()
            print_colored("\n=== ДОБАВЛЕНИЕ ОПЕРАЦИИ ===", Colors.CYAN, bold=True)
            try:
                cid = int(input("ID контрагента: "))
                # Проверяем, что контрагент существует
                name = system.get_contractor_name(cid)
                if not name:
                    print_colored("Ошибка: контрагент с таким ID не найден!", Colors.RED)
                    input("\nНажмите Enter...")
                    continue

                print(f"Контрагент: {name}")
                print_colored("\nТип операции:", Colors.YELLOW)
                print("  1 — Отгрузка товара / услуги (контрагент ДОЛЖЕН НАМ)")
                print("  2 — Оплата ОТ контрагента (он погашает долг)")
                print("  3 — Наша оплата контрагенту (МЫ ДОЛЖНЫ или платим аванс)")
                print("  4 — Поступление товара/услуг от контрагента (увеличивает НАШ долг)")

                op_type = input("Выберите тип (1-4): ").strip()
                doc = input("Номер документа: ").strip()
                desc = input("Комментарий (необязательно): ").strip()
                op_date = input_date("Дата операции (ГГГГ-ММ-ДД, Enter = сегодня): ")

                debit, credit = 0.0, 0.0  # Инициализируем нулями

                if op_type == "1":
                    # Отгрузка — контрагент должен нам, растёт кредит
                    credit = input_positive_float("Сумма отгрузки: ")
                elif op_type == "2":
                    # Оплата от контрагента — гасим его долг, растёт дебет
                    debit = input_positive_float("Сумма оплаты от контрагента: ")
                elif op_type == "3":
                    # Наша оплата — мы гасим свой долг или даём аванс, растёт дебет
                    debit = input_positive_float("Сумма нашей оплаты: ")
                elif op_type == "4":
                    # Поступление от контрагента — растёт наш долг (кредиторка), тоже дебет
                    debit = input_positive_float("Сумма поступления: ")
                else:
                    print_colored("Неверный тип операции.", Colors.RED)
                    input("\nНажмите Enter...")
                    continue

                # Добавляем операцию и получаем новое сальдо
                new_balance = system.add_operation(cid, doc, debit, credit, desc, op_date)
                print_colored(f"\n✓ Операция добавлена! Текущее сальдо: {format_balance(new_balance)}", Colors.GREEN)

            except ValueError:
                print_colored("Ошибка: введите числовой ID!", Colors.RED)

        # ---------- 5. История операций ----------
        elif choice == "5":
            clear_screen()
            system.list_contractors()
            try:
                cid = int(input("\nID контрагента для просмотра истории: "))
                clear_screen()
                system.show_history(cid)
            except ValueError:
                print_colored("Ошибка: введите числовой ID!", Colors.RED)

        # ---------- 6. Акт сверки ----------
        elif choice == "6":
            clear_screen()
            system.list_contractors()
            print_colored("\n=== ФОРМИРОВАНИЕ АКТА СВЕРКИ ===", Colors.CYAN, bold=True)
            try:
                cid = int(input("ID контрагента: "))
                name = system.get_contractor_name(cid)
                if not name:
                    print_colored("Контрагент не найден!", Colors.RED)
                    input("\nНажмите Enter...")
                    continue
                start = input_date("Дата начала периода (ГГГГ-ММ-ДД): ")
                end = input_date("Дата окончания периода (ГГГГ-ММ-ДД): ")
                if start > end:
                    print_colored("Ошибка: начальная дата не может быть позже конечной!", Colors.RED)
                    input("\nНажмите Enter...")
                    continue
                clear_screen()
                system.get_act_of_reconciliation(cid, start, end)
            except ValueError:
                print_colored("Ошибка: введите числовой ID!", Colors.RED)

        # ---------- 0. Выход ----------
        elif choice == "0":
            print_colored("\nДо свидания!", Colors.CYAN)
            system.close()
            break  # Выходим из бесконечного цикла

        # ---------- Неизвестная команда ----------
        else:
            print_colored("Неверная команда. Попробуйте ещё раз.", Colors.RED)

        # Пауза перед следующей итерацией (чтобы пользователь увидел результат)
        input(f"\n{Colors.YELLOW}Нажмите Enter для продолжения...{Colors.RESET}")


# ============================================================
# ТОЧКА ВХОДА
# ============================================================
if __name__ == "__main__":
    """
    Если скрипт запущен напрямую (не импортирован как модуль),
    запускаем главное меню.
    """
    main_menu()

