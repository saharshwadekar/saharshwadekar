![GithubBackgournd](https://github.com/saharshwadekar/saharshwadekar/assets/99036174/66acab80-6ba6-4ac8-b9ed-f8a117e1f605)
```cpp
#include <iostream>
#include <vector>
#include <map>
using namespace std;

class SaharshWadekar
{
private:
    string role;
    vector<string> coreDomains;
    map<string, string> contact;

public:
    SaharshWadekar()
    {
        role = "Software Engineer | Full-Stack & Salesforce Developer";

        coreDomains = {
            "AI-Augmented Development",
            "Full-Stack Engineering",
            "Salesforce Backend Systems",
            "Scalable API Design",
            "Distributed Systems"
        };

        contact["LinkedIn"] = "https://linkedin.com/in/saharshwadekar";
        contact["GitHub"]   = "https://github.com/saharshwadekar";
        contact["Email"]    = "mailto:saharshwadekar@gmail.com";
    }

    void introduction()
    {
        cout << "Hi, I'm Saharsh Wadekar 👋" << endl;
        cout << role << endl << endl;
    }

    void currentWork()
    {
        cout << "🚀 Currently Working On:" << endl;
        cout << "- AI-driven organizational product (Next.js + .NET + LLMs)" << endl;
        cout << "- Salesforce backend systems (Apex + LWC)" << endl;
        cout << "- Scalable mobile applications using React Native" << endl << endl;
    }

    vector<string> techStack()
    {
        return {
            "JavaScript (ES6+)", "TypeScript", "Python",
            "Next.js", "React Native", ".NET",
            "Salesforce Apex", "LWC",
            "TensorFlow", "REST/SOAP APIs",
            "PostgreSQL", "MySQL"
        };
    }

    void highlights()
    {
        cout << "💡 Highlights:" << endl;
        cout << "- Improved system performance by ~90% using AI-augmented SDLC" << endl;
        cout << "- Built onboarding workflows for 150+ distributors" << endl;
        cout << "- Developed ML model with 96% prediction accuracy" << endl << endl;
    }

    map<string, string> getContact()
    {
        return contact;
    }

    string mindset()
    {
        return "Building scalable systems, solving real-world problems, and leveraging AI to accelerate development.";
    }
};
```
