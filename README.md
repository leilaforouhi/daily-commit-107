def count_occurrences(items, target):
    return items.count(target)

if __name__ == "__main__":
    numbers = [1, 3, 5, 3, 7, 3, 9]
    target = 3

    print(f"List: {numbers}")
    print(f"Occurrences of {target}: {count_occurrences(numbers, target)}")
