# Password_Generator
🛡️ PyPassword Generator
A simple yet effective Python script that generates highly secure, randomized passwords based on user-defined criteria. This project was built to practice list manipulation, loops, and the random module.

🚀 How It Works
The program prompts the user for the number of letters, numbers, and symbols they wish to include. It then:

1.Picks random characters from pre-defined lists.

2.Combines them into a list.

3.Shuffles the entire list to ensure the password doesn't follow a predictable pattern (e.g., letters first, then numbers).

4.Converts the final list back into a secure string.

🛠️ Features
Customizable Length: You decide exactly how many letters, numbers, and symbols you want.

True Randomization: Uses random.choice for selection and random.shuffle for sequence randomization.

Secure: Helps prevent "pattern-based" passwords that are easier for hackers to crack.

📋 Prerequisites
To run this project, you just need Python 3.x installed on your machine. No external libraries are required!

💻 Installation & Usage
Clone the repository:

Bash
git clone https://github.com/your-username/password-generator.git
Navigate to the directory:

Bash
cd password-generator
Run the script:

Bash
python main.py
🕹️ Example Output
Plaintext
Welcome to Password Generator!
How many letters do you want in your password?
4
How many numbers do you want in your password?
2
How many symbols do you want in your password?
2

Generated Password: g#7K2!zP
📜 License
This project is open-source and available under the MIT License.
