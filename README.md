# FinalProjectWeek4
This will be used for my final project
Description:
This program encrypts or decrypts text files using a monoalphabetic substitution cipher generated from a keyword.
The keyword is processed by removing duplicate letters,converting to uppercase, and appending unused letters of the
alphabet in reverse order. The program is executed using
command-line arguments following this format:

crypt -e -kKEYWORD input.txt output.txt
crypt -d -kKEYWORD input.txt output.txt

-e : Encrypt the input file
-d : Decrypt the input file
-k : Supply the required keyword
The program will produce an error if a keyword is not supplied.
===============================================================
*/

#include <iostream>
#include <fstream>
#include <string>
#include <cctype>
using namespace std;

// Function to create substitution alphabet from keyword
string buildCipherAlphabet(string keyword)
{
    string result = "";
    string upper = "";

    // Convert keyword to uppercase
    for (char c : keyword)
    {
        upper += toupper(c);
    }

    // Add unique letters from the keyword
    for (char c : upper)
    {
        if (isalpha(c) && result.find(c) == string::npos)
        {
            result += c;
        }
    }

    // Append remaining letters in reverse order
    for (char letter = 'Z'; letter >= 'A'; letter--)
    {
        if (result.find(letter) == string::npos)
        {
            result += letter;
        }
    }

    return result;
}

int main(int argc, char* argv[])
{
    string mode, keyword, inputFile, outputFile;

    // check for correct number of arguments
    if (argc < 5) {
        cout << "Usage: crypt -e|-d -kKEYWORD input.txt output.txt\n";
        return 1;
    }

    // argument parser
    for (int i = 1; i < argc; ++i) {
        string arg = argv[i];

        if (arg == "-e" || arg == "-d") {
            mode = arg;
        }
        else if (arg.rfind("-k", 0) == 0) {
            // -kWORD (no space)
            keyword = arg.substr(2);
        }
        else if (inputFile.empty()) {
            inputFile = arg;
        }
        else if (outputFile.empty()) {
            outputFile = arg;
        }
        else {
            cout << "Error: Too many arguments.\n";
            return 1;
        }
    }

    // keyword required
    if (keyword.empty()) {
        cout << "Error: keyword required. Use -kWORD\n";
        return 1;
    }

    // Build cipher alphabet
    string plain = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    string cipher = buildCipherAlphabet(keyword);

    // Open files
    ifstream in(inputFile);
    ofstream out(outputFile);

    if (!in.is_open() || !out.is_open())
    {
        cout << "Error opening files." << endl;
        return 1;
    }

    char ch;
    while (in.get(ch))
    {
        if (isalpha(ch))
        {
            bool isLower = islower(ch);
            char upper = toupper(ch);
            char newChar;

            if (mode == "-e")
            {
                // Encrypt: plain → cipher
                size_t pos = plain.find(upper);
                newChar = cipher[pos];
            }
            else if (mode == "-d")
            {
                // Decrypt: cipher → plain
                size_t pos = cipher.find(upper);
                newChar = plain[pos];
            }
            else
            {
                cout << "Invalid mode." << endl;
                return 1;
            }

            // Restore lowercase if needed
            if (isLower)
                newChar = tolower(newChar);

            out.put(newChar);
        }
        else
        {
            // Non-letters copied unchanged
            out.put(ch);
        }
    }

    in.close();
    out.close();

    cout << "Operation complete. Output saved to " << outputFile << endl;
    return 0;
}