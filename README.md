# task_project_ppl# Smart To-Do List Application

# Initialize the tasks dictionary with days of the week
tasks = {
    "Monday": [],
    "Tuesday": [],
    "Wednesday": [],
    "Thursday": [],
    "Friday": [],
    "Saturday": [],
    "Sunday": []
}

def show_menu():
    print("\nWeekly Smart To-Do List")
    print("1. Add a Task")
    print("2. View All Tasks (Weekly)")
    print("3. Mark Task as Completed")
    print("4. Exit")

def add_task():
    day = input("Enter the day of the week: ").capitalize()
    if day in tasks:
        task_desc = input(f"Enter the task for {day}: ")
        tasks[day].append({"task": task_desc, "completed": False})
        print(f"Task added to {day}!")
    else:
        print("Invalid day! Please enter a valid day of the week.")

def view_tasks():
    print("\nYour Weekly Schedule")
    for day, day_tasks in tasks.items():
        print(f"{day}:")
        if not day_tasks:
            print(" (No tasks)")
        else:
            for idx, task in enumerate(day_tasks, start=1):
                status = "[*]" if task["completed"] else "[ ]"
                print(f"  {idx}. {status} {task['task']}")

def mark_task_completed():
    day = input("Which day's task do you want to complete?: ").capitalize()
    if day in tasks and tasks[day]:
        for idx, task in enumerate(tasks[day], start=1):
            status = "completed" if task["completed"] else "pending"
            print(f"{idx}. {task['task']} ({status})")
        
        try:
            task_num = int(input("Enter the task number to mark as completed: "))
            if 1 <= task_num <= len(tasks[day]):
                tasks[day][task_num - 1]["completed"] = True
                print(f"Task marked as completed for {day}!")
            else:
                print("Invalid task number.")
        except ValueError:
            print("Please enter a valid number.")
    else:
        print("No tasks found for that day or invalid day.")

def main():
    while True:
        show_menu()
        choice = input("Enter choice (1-4): ")
        
        if choice == '1':
            add_task()
        elif choice == '2':
            view_tasks()
        elif choice == '3':
            mark_task_completed()
        elif choice == '4':
            print("Goodbye!")
            break
        else:
            print("Invalid choice! Please try again.")

if __name__ == "__main__":
    main()
