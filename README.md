[ConsoleApplica
// ConsoleApplication9.cpp : This file contains the 'main' function. Program execution begins and ends there.
//

#include <iostream>
#include <string>
#include <fstream>
#include <sstream>
#include <iomanip>

using namespace std;

// 1. دالة التشفير وفك التشفير بطريقة قيصر (Caesar Cipher)
string caesarCipher(string text, int shift, bool encrypt) {
    string result = "";
    if (!encrypt) {
        shift = -shift;
    }

    for (int i = 0; i < text.length(); i++) {
        char c = text[i];
        if (isalpha(c)) {
            char base = isupper(c) ? 'A' : 'a';
            c = (c - base + (shift % 26) + 26) % 26 + base;
        }
        result += c;
    }
    return result;
}

// 2. دالة تشفير XOR مع تحويل الناتج لـ Hex عشان يتنسخ بسهولة في الكونسول
string xorEncryptHex(string text, string key) {
    stringstream ss;
    for (int i = 0; i < text.length(); i++) {
        unsigned char xored = text[i] ^ key[i % key.length()];
        ss << hex << setw(2) << setfill('0') << (int)xored;
    }
    return ss.str();
}

// 3. دالة فك تشفير XOR من Hex للنص الأصلي
string xorDecryptHex(string hexText, string key) {
    string result = "";
    for (int i = 0; i < hexText.length(); i += 2) {
        string byteString = hexText.substr(i, 2);
        char c = (char)strtol(byteString.c_str(), nullptr, 16);
        result += c ^ key[(i / 2) % key.length()];
    }
    return result;
}

// 4. دالة معالجة الملفات (تشفير وفك تشفير الملفات)
string xorRaw(string text, string key) {
    string result = text;
    for (int i = 0; i < text.length(); i++) {
        result[i] = text[i] ^ key[i % key.length()];
    }
    return result;
}

void processFile(string inputPath, string outputPath, string key) {
    ifstream inFile(inputPath, ios::binary);
    if (!inFile) {
        cout << "\n[Error] Could not open input file! Make sure it exists.\n";
        return;
    }

    ofstream outFile(outputPath, ios::binary);
    string line;
    while (getline(inFile, line)) {
        outFile << xorRaw(line, key) << "\n";
    }

    inFile.close();
    outFile.close();
    cout << "\n[Success] File processed and saved to: " << outputPath << "\n";
}

// 5. القائمة الرئيسية
void showMenu() {
    cout << "\n========================================\n";
    cout << "       CIPHER VAULT - SECURITY TOOL     \n";
    cout << "========================================\n";
    cout << "1. Encrypt Message (Caesar Shift)\n";
    cout << "2. Decrypt Message (Caesar Shift)\n";
    cout << "3. Encrypt Message (Password XOR - Hex)\n";
    cout << "4. Decrypt Message (Password XOR - Hex)\n";
    cout << "5. Encrypt / Decrypt Text File (.txt)\n";
    cout << "6. Exit\n";
    cout << "----------------------------------------\n";
    cout << "Choose an option (1-6): ";
}

int main() {
    int choice, shift;
    string text, key, inFile, outFile;

    while (true) {
        showMenu();
        cin >> choice;
        cin.ignore();

        if (choice == 6) {
            cout << "Exiting CipherVault. Stay safe!\n";
            break;
        }

        switch (choice) {
        case 1:
            cout << "Enter message to encrypt: ";
            getline(cin, text);
            cout << "Enter shift key (number): ";
            cin >> shift;
            cout << "Encrypted Text: " << caesarCipher(text, shift, true) << "\n";
            break;

        case 2:
            cout << "Enter message to decrypt: ";
            getline(cin, text);
            cout << "Enter shift key (number): ";
            cin >> shift;
            cout << "Decrypted Text: " << caesarCipher(text, shift, false) << "\n";
            break;

        case 3:
            cout << "Enter message to encrypt: ";
            getline(cin, text);
            cout << "Enter secret password: ";
            getline(cin, key);
            cout << "Encrypted Hex: " << xorEncryptHex(text, key) << "\n";
            break;

        case 4:
            cout << "Enter Encrypted Hex: ";
            getline(cin, text);
            cout << "Enter secret password: ";
            getline(cin, key);
            cout << "Decrypted Text: " << xorDecryptHex(text, key) << "\n";
            break;

        case 5:
            cout << "Enter input file name (e.g., Secret.txt): ";
            getline(cin, inFile);
            cout << "Enter output file name (e.g., locked.txt): ";
            getline(cin, outFile);
            cout << "Enter secret password: ";
            getline(cin, key);
            processFile(inFile, outFile, key);
            break;

        default:
            cout << "[Invalid] Please choose a number between 1 and 6.\n";
        }
    }
    return 0;
}

// Run program: Ctrl + F5 or Debug > Start Without Debugging menu
// Debug program: F5 or Debug > Start Debugging menu

// Tips for Getting Started: 
//   1. Use the Solution Explorer window to add/manage files
//   2. Use the Team Explorer window to connect to source control
//   3. Use the Output window to see build output and other messages
//   4. Use the Error List window to view errors
//   5. Go to Project > Add New Item to create new code files, or Project > Add Existing Item to add existing code files to the project
//   6. In the future, to open this project again, go to File > Open > Project and select the .sln file
