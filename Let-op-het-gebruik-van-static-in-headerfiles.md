# Vuistregel

Een handige vuistregel is dat je `static` in header files alleen mag gebruiken in een class. Dus:

    class GoedeNaam
    {
    public:
      static void MethodeDieGeenInstanceVariabeleNodigHeeft();

      static const std::string CONSTANTE;
    };

maar niet
    
    static const std::string ANDERE_CONSTANTE="iets";

"Waarom niet?" vraag je je misschien af. Dit komt omdat `static` binnen een `class` declaratie iets heel anders betekent dan daarbuiten.

# `static` in een `class` declaratie

Als je in een `class` declaratie het keyword `static` gebruikt, dan betekent dat dat die method, of die variabele, hetzelfde is voor alle objecten van dat type: Het is een class-method of een class-variabele, en niet een instance-method of een instance-variabele.

# `static` buiten een `class` declaratie

Buiten een `class` declaratie wil `static` zeggen dat die variabele of die functie alleen gebruikt kan worden in de cpp file waarin die staat. In C wordt `static` op die manier gebruikt om name-clashes (twee functies met dezelfde naam, maar in verschillende c-files) te voorkomen. In c++ gebruiken we daarvoor liever namespaces.

# Hoe dan wel?

Zorg dat je het verschil weet tussen een _declaratie_ en een _definitie_. Een declaratie dient om de compiler te vertellen _dat iets bestaat_, en een definitie vertelt de compiler _wat het is_. Declaraties horen in een header-file, definities in een cpp file.

Voorbeelden van declaraties:

    void functienaam();

    extern const std::string ANDERE_CONSTANTE;

Voorbeelden van definities:

    void functienaam()
    {
      std::cout << "Hello, world\n";
    }

    const std::string ANDERE_CONSTANTE = "iets";
