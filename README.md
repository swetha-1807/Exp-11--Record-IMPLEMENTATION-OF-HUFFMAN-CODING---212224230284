# Exp-11--Record-IMPLEMENTATION-OF-HUFFMAN-CODING---212224230284

## NAME: SWETHA K
## REGISTER NUMBER : 212224230284

## Aim

To develop a Python program to implement Huffman Coding technique for data compression by assigning variable-length binary codes to characters based on their frequency.

## Software Required

Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

## Algorithm

Step 1: Get the input text from the user.

Step 2: Find the frequency of each character in the given string.

Step 3: Create tree nodes containing characters and their corresponding frequencies.

Step 4: Arrange the nodes in ascending order based on their frequencies.

Step 5: Combine the two nodes with the lowest frequencies to construct the Huffman tree.

Step 6: Generate binary codes by traversing the tree. Assign 0 for the left branch and 1 for the right branch.

Step 7: Display each character along with its corresponding Huffman code.

## Program

```

input_string = "huffman coding"

frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

nodes = [[char, freq] for char, freq in frequency.items()]

while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")

```

## Output


<img width="371" height="242" alt="image" src="https://github.com/user-attachments/assets/fd487d40-b5be-47f8-ac61-81ff06241041" />

## Result

Thus, the Huffman Coding technique was successfully implemented using Python. The program generates variable-length binary codes based on character frequencies, helping to achieve efficient data compression.
