---
num: "04"
slug: "02-spheres-materiaux"
series: "R3D"
title: "Des sphères, de la lumière, des matériaux."
lede: "Hier, un dégradé de ciel. Aujourd'hui, une équation du second degré, une interface C++, des rayons qui rebondissent au hasard et un morceau de verre. Quatre modules de plus, tout le code, et à la fin une image qui ressemble enfin à quelque chose."
publishDate: 2026-11-19
readingTime: 44
tags:
  - "C++"
  - "Raytracing"
  - "Maths"
  - "Matériaux"
sections:
  - num: "01"
    kicker: "ARCHITECTURE"
  - num: "02"
    kicker: "LA SPHÈRE"
  - num: "03"
    kicker: "LES NORMALES"
  - num: "04"
    kicker: "PLUSIEURS OBJETS"
  - num: "05"
    kicker: "ANTIALIASING"
  - num: "06"
    kicker: "LE DIFFUS"
  - num: "07"
    kicker: "MÉTAL ET VERRE"
  - num: "08"
    kicker: "RÉCAP"
nextSlug: "03-triangles-obj-performance"
glossary:
  "#pragma":
    title: "#pragma once"
    text: "Un header peut être inclus plusieurs fois par le même fichier, directement ou par un autre header. Cette ligne garantit qu'il n'est collé qu'une fois."
    example: "Sans elle : « redefinition of struct Vec3 »."
  "#include":
    text: "Colle le contenu d'un autre fichier à cet endroit, avant la compilation. Ce n'est pas un import : c'est un copier-coller de texte."
    example: "<cmath> : bibliothèque standard. \"math/vec3.h\" : un fichier du projet."
  namespace:
    text: "Range tous les noms du fichier sous un préfixe. Deux bibliothèques peuvent ainsi avoir chacune leur Vec3 sans conflit."
    example: "Hors du namespace, on écrit r3d::Vec3."
  struct:
    text: "Regroupe plusieurs valeurs sous un seul nom. Tout y est visible de l'extérieur : c'est un simple paquet de données."
    example: "Vec3{1, 2, 3} remplit x, y et z dans l'ordre."
  double:
    text: "Un nombre à virgule, précis sur environ 15 chiffres. C'est le type de toutes les coordonnées et de toutes les couleurs du projet."
    example: "double t = 0.5;"
  const:
    text: "Promet de ne rien modifier. Sur une variable : sa valeur est fixée. Sur un paramètre : la fonction le lit sans y toucher. Après une méthode : l'objet ne change pas."
    example: "length() const : demander la longueur ne modifie pas le vecteur."
  "&":
    title: "& : la référence"
    text: "La fonction reçoit l'original au lieu d'une copie. Avec const devant, elle peut le lire mais pas le modifier : c'est la façon habituelle de passer un objet."
    example: "dot(const Vec3& a, …) : a est le vecteur de l'appelant, prêté en lecture."
  inline:
    text: "Autorise la même fonction à exister dans tous les fichiers qui incluent le header. Le compilateur peut aussi coller son calcul là où on l'appelle, sans vrai appel."
    example: "Sans inline : « multiple definition of operator+ » à l'édition de liens."
  using:
    text: "Donne un autre nom à un type, ou importe un nom pour ne plus écrire son préfixe."
    example: "using Point3 = Vec3; Point3 et Vec3 sont exactement le même type."
  sqrt:
    title: "std::sqrt"
    text: "La racine carrée, fournie par <cmath>. C'est l'opération la plus coûteuse du fichier."
    example: "std::sqrt(9.0) vaut 3.0."
  return:
    text: "Renvoie une valeur et quitte la fonction. Le type de cette valeur est écrit au début de la ligne, avant le nom de la fonction."
    example: "double length() renvoie un double."
  namespace {:
    title: "namespace { }"
    text: "Un namespace sans nom : ce qui est dedans n'est visible que dans ce fichier. Une aide locale, invisible pour le reste du projet."
  TEST_CASE:
    text: "Déclare un test. Le premier texte le nomme, le second, entre crochets, est un tag qui permet de lancer un groupe de tests."
    example: "./build/r3d_tests \"[vec3]\" : seulement les tests taggés vec3."
  REQUIRE_THAT:
    text: "Vérifie une condition avec un comparateur. Si elle échoue, le test s'arrête et affiche les deux valeurs."
  WithinAbs:
    text: "Le comparateur des nombres à virgule : vrai si l'écart est plus petit que la tolérance donnée."
    example: "WithinAbs(1.0, 1e-12) : à un millionième de millionième près."
  cmake:
    text: "L'outil qui décrit le projet (quels fichiers, quelles bibliothèques) et pilote la compilation. Sa recette est dans CMakeLists.txt."
  -B:
    text: "Le dossier où CMake range tout ce qu'il génère. Le code source reste propre, et supprimer ce dossier remet tout à zéro."
    example: "-B build : tout va dans build/."
  -G:
    text: "Choisit l'outil qui exécutera réellement la compilation."
    example: "-G Ninja : plus rapide que make, et il ne recompile que ce qui a changé."
  --build:
    text: "Compile le projet déjà configuré dans ce dossier. Seuls les fichiers modifiés depuis la dernière fois sont recompilés."
  ctest:
    text: "Lance tous les tests déclarés dans CMakeLists.txt et affiche un bilan."
  --test-dir:
    text: "Le dossier de build où ctest trouve les tests."
  --output-on-failure:
    text: "N'affiche le détail d'un test que s'il échoue. Quand tout passe, une ligne par test suffit."
  "&&":
    title: "&& : et"
    text: "Dans du C++, vrai seulement si les deux conditions le sont, et la seconde n'est même pas évaluée si la première est fausse. Dans une commande de terminal, lance la commande de droite seulement si celle de gauche a réussi."
    example: "insideUnitSphere && lengthSquared > TOO_SMALL : dans la sphère, et pas au centre."
  CMAKE_BUILD_TYPE:
    text: "Le mode de compilation. Debug garde de quoi déboguer et n'optimise pas, Release optimise et rend le programme beaucoup plus rapide."
    example: "cmake -B build -DCMAKE_BUILD_TYPE=Release"
  add_library:
    text: "Déclare une bibliothèque : un ensemble de fichiers compilés une fois, que d'autres programmes du projet peuvent utiliser."
    example: "add_library(r3d_core STATIC ...) : le moteur, partagé par r3d et r3d_tests."
  STATIC:
    text: "Une bibliothèque statique : son code compilé est copié dans chaque programme qui l'utilise. Il faut au moins un fichier .cc à compiler."
    example: "Sans aucun fichier : « No SOURCES given to target »."
  add_executable:
    text: "Déclare un programme : des fichiers compilés et assemblés en un exécutable qu'on peut lancer."
    example: "add_executable(r3d src/main.cc) produit build/r3d."
  include:
    title: "include() dans CMake"
    text: "Charge un module CMake : un fichier qui ajoute de nouvelles commandes. Rien à voir avec le #include du C++."
    example: "include(FetchContent) rend FetchContent_Declare disponible."
  class:
    text: "Comme un struct, mais tout y est privé par défaut. On l'utilise dès qu'il y a une règle à protéger : les données sont cachées, on n'y accède que par des fonctions."
    example: "class Image : la taille et les pixels sont privés, seules pixel() et setPixel() y touchent."
  "public:":
    text: "Ouvre la partie visible de la classe : tout ce qui suit peut être appelé de l'extérieur, jusqu'au prochain private:."
    example: "image.width() est permis parce que width() est sous public:."
  "private:":
    text: "Ouvre la partie cachée de la classe : tout ce qui suit n'est utilisable que par les fonctions de la classe elle-même."
    example: "image.width_ = 0; hors de la classe : erreur « width_ is private »."
  int:
    text: "Un nombre entier, positif ou négatif, sans virgule. Assez grand pour des coordonnées de pixel, pas pour tout."
    example: "int x = 3;"
  void:
    text: "Indique qu'une fonction ne renvoie rien. Elle agit, par exemple elle écrit, mais ne produit pas de valeur."
    example: "void writePpm(...) écrit le fichier et ne renvoie rien."
  if:
    text: "Exécute le bloc qui suit seulement si la condition entre parenthèses est vraie."
    example: "if (width <= 0) { ... } : seulement pour une largeur nulle ou négative."
  <=:
    text: "Inférieur ou égal."
    example: "width <= 0 est vrai pour 0 et pour -5."
  for:
    title: "for (élément : collection)"
    text: "La boucle sur une collection : le corps s'exécute une fois par élément, sans indice. Avec const & devant le nom, chaque élément est lu sur place, sans copie."
    example: "for (const std::shared_ptr<Hittable>& object : objects_) : sans le &, chaque tour copierait le pointeur et toucherait son compteur."
  ++:
    text: "Ajoute 1 à une variable. C'est le pas habituel d'une boucle."
    example: "++y : y passe de 3 à 4."
  std::vector:
    text: "Un tableau qui gère lui-même sa mémoire : il peut changer de taille, et sa mémoire est libérée toute seule quand il disparaît. Les cases sont rangées côte à côte."
    example: "std::vector<Color> : un tableau de couleurs."
  static_cast:
    text: "Convertit une valeur vers un autre type, de façon explicite et visible. Entre chevrons, le type d'arrivée."
    example: "static_cast<int>(2.9) vaut 2 : la partie décimale est coupée."
  <<:
    text: "Sur un flux, verse la valeur de droite dans le flux de gauche. Les envois s'enchaînent dans l'ordre."
    example: "out << 255 << ' ' << 0 écrit « 255 0 »."
  std::clamp:
    text: "Bloque une valeur entre un minimum et un maximum : en dessous on prend le minimum, au-dessus le maximum. Fournie par <algorithm>."
    example: "std::clamp(1.3, 0.0, 0.999) vaut 0.999."
  \n:
    title: "\\n : le retour à la ligne"
    text: "Deux caractères dans le code, un seul dans le fichier : le saut de ligne."
    example: "out << \"255\\n\" écrit 255 puis passe à la ligne."
  std::ostringstream:
    text: "Un flux qui écrit dans une chaîne en mémoire au lieu d'un fichier. Idéal pour un test : on lit ensuite tout ce qui a été écrit."
    example: "out.str() renvoie le texte écrit dans out."
  str():
    text: "Renvoie tout le texte écrit jusqu'ici dans un std::ostringstream."
  REQUIRE:
    text: "Vérifie qu'une condition est vraie. Si elle est fausse, le test s'arrête et affiche les deux côtés de la comparaison."
    example: "REQUIRE(out.str() == expected)"
  ==:
    text: "Teste l'égalité. Sûr pour des entiers et des chaînes, piégeux pour des nombres à virgule."
    example: "out.str() == expected : les deux textes sont identiques."
  at(:
    title: "Ray::at"
    text: "Renvoie le point du rayon atteint après t pas : l'origine plus t fois la direction."
    example: "ray.at(0) est l'origine, ray.at(2) deux pas plus loin."
  "::":
    title: ":: : l'appartenance"
    text: "Sépare un préfixe du nom qu'il contient : un namespace et sa fonction, ou une classe et sa méthode définie hors de la classe."
    example: "r3d::Camera, std::sqrt, Camera::rayForPixel."
  Camera::Camera:
    title: "Camera::Camera : le constructeur"
    text: "La fonction qui fabrique une caméra, écrite dans le .cc. Le premier Camera dit à quelle classe elle appartient, le second que c'est son constructeur : il porte le nom de la classe."
    example: "r3d::Camera camera(400, 16.0 / 9.0); appelle ce constructeur."
  main:
    title: "int main()"
    text: "Le point d'entrée : le système appelle cette fonction au lancement du programme. Le nombre qu'elle renvoie devient le code de sortie, 0 voulant dire « tout s'est bien passé »."
    example: "Sans main, l'éditeur de liens refuse de produire un exécutable : « undefined reference to main »."
  std::cout:
    text: "La sortie standard du programme. Ici, elle reçoit l'image, et le shell la redirige vers un fichier avec >."
    example: "./build/r3d > image.ppm : tout ce qui passe par std::cout finit dans image.ppm."
  std::clog:
    text: "La sortie d'erreur, réservée aux messages. Elle reste dans le terminal même quand la sortie standard est redirigée, donc elle ne pollue jamais l'image."
    example: "La progression « Lignes restantes » passe par ici."
  std::flush:
    text: "Force l'affichage immédiat de ce qui attend dans le flux. Sans lui, le message peut rester en mémoire et n'apparaître qu'à la fin."
  std::optional:
    title: "std::optional : une valeur, ou rien"
    text: "Une boîte qui contient soit une valeur, soit rien. Ici, une distance d'impact, ou rien quand le rayon rate la sphère. Le cas « rien » fait partie du type : l'appelant ne peut pas l'oublier."
    example: "std::optional<double> t : soit un t, soit vide. Plus besoin d'une valeur magique comme -1.0 pour dire « raté »."
  std::nullopt:
    text: "La boîte vide d'un std::optional. La renvoyer veut dire « pas de résultat » : ici, le rayon ne touche pas la sphère."
    example: "return std::nullopt; quand le discriminant est négatif."
  has_value():
    text: "Demande à un std::optional s'il contient une valeur. Ici : le rayon a-t-il touché la sphère ?"
    example: "if (t.has_value()) : on ne lit la distance que si elle existe."
  .value():
    text: "Sort la valeur d'un std::optional. Sur une boîte vide, le programme s'arrête avec une exception : on vérifie has_value() avant."
    example: "ray.at(t.value()) : le point du rayon à la distance de l'impact."
  bool:
    text: "Un type qui ne vaut que vrai ou faux. Ici, c'est la réponse de contains et de surrounds, et le drapeau frontFace de la fiche d'impact."
    example: "bool frontFace = false; : par défaut, on suppose que le rayon vient de l'intérieur, jusqu'à ce que setFaceNormal tranche."
  else:
    text: "La branche exécutée quand la condition du if est fausse. Dans setFaceNormal, c'est le cas où le rayon arrive de l'intérieur."
    example: "if (frontFace) { … } else { normal = -outwardNormal; }"
  "!":
    title: "! : la négation"
    text: "Inverse un booléen : vrai devient faux. Dans la sphère, il se lit « si la racine n'est pas dans la plage »."
    example: "!rayT.surrounds(nearRoot) : la racine proche est hors de la plage, on essaie la lointaine."
  virtual:
    text: "Rend une méthode polymorphe : l'appel exécute la version du vrai type de l'objet, choisie à l'exécution. C'est ce qui permet à la liste de demander intersect à une Shape et d'obtenir la réponse de la sphère."
    example: "Sans virtual, shape->intersect(...) appellerait la version de Shape, qui n'existe pas, au lieu de celle de Sphere."
  = 0:
    title: "= 0 : méthode virtuelle pure"
    text: "Déclare une méthode sans corps, que chaque classe dérivée doit fournir. Une classe qui en contient une est abstraite : on ne peut pas en créer d'objet."
    example: "Hittable h; ne compile pas : « cannot declare variable 'h' to be of abstract type 'Hittable' »."
  ~Hittable:
    title: "~Hittable() : le destructeur"
    text: "La méthode appelée automatiquement quand un objet disparaît : fin du bloc pour une variable locale, dernier propriétaire pour un pointeur partagé. C'est là qu'un objet rend ce qu'il possède (RAII)."
    example: "Quand la scène est détruite, chaque primitive passe par son destructeur, via celui de Hittable, puisqu'il est virtuel."
  ~Shape:
    title: "~Shape() : le destructeur"
    text: "Le destructeur de l'interface Shape. Virtuel, il garantit que détruire une forme à travers un pointeur de Shape détruit bien une sphère, et pas seulement sa partie Shape."
    example: "virtual ~Shape() = default; : rien à faire de spécial, mais appelé selon le vrai type de l'objet."
  = default:
    text: "Demande au compilateur d'écrire la version standard d'une fonction spéciale, ici le destructeur. On a besoin qu'il soit virtuel, pas qu'il fasse quelque chose de particulier."
    example: "virtual ~Hittable() = default; : un destructeur vide, mais appelé selon le vrai type de l'objet."
  ->:
    title: "-> : lire à travers"
    text: "Accède à un membre de ce qui est désigné. Sur un std::optional, lit un champ de la fiche contenue. Sur un pointeur (std::shared_ptr), appelle une méthode de l'objet pointé."
    example: "hit->t lit la distance de la fiche ; object->hit(...) pose la question à l'objet pointé. Sur un optional vide, hit->t lit n'importe quoi : vérifier has_value() avant."
  public Hittable:
    title: ": public Hittable"
    text: "Après le nom de la classe, « : public Hittable » déclare qu'elle hérite de l'interface : elle signe le contrat, et peut être utilisée partout où un Hittable est attendu."
    example: "class Primitive final : public Hittable : une Primitive se range dans une liste de Hittable."
  public Shape:
    title: ": public Shape"
    text: "Déclare que la classe hérite de l'interface Shape : elle promet de fournir intersect, et peut être rangée partout où une Shape est attendue."
    example: "class Sphere final : public Shape : une sphère est une forme, sans matériau."
  final:
    text: "Interdit d'hériter de cette classe. Personne n'a besoin de dériver une sphère ou une liste, on le dit."
    example: "class BigSphere : public Sphere ne compile pas : « cannot derive from 'final' base 'Sphere' »."
  override:
    text: "Affirme que cette méthode répond à une méthode virtuelle de la classe de base. Si la signature ne correspond pas exactement, la compilation échoue au lieu de créer en silence une méthode de plus."
    example: "Oublier le const de hit avec override : « marked 'override', but does not override »."
  Sphere::Sphere:
    title: "Sphere::Sphere : le constructeur"
    text: "La fonction qui fabrique une sphère, écrite dans le .cc. Le nom répété se lit « le constructeur de la classe Sphere »."
    example: "r3d::Sphere sphere(r3d::Point3{0, 0, -5}, 1.0); passe par cette fonction."
  center_(center):
    title: "La liste d'initialisation"
    text: "Après les deux-points, avant l'accolade : les membres reçoivent leur valeur au moment où l'objet naît, plutôt que d'être créés vides puis remplis."
    example: ": center_(center), radius_(radius) : la sphère naît avec son centre et son rayon."
  std::shared_ptr:
    text: "Un pointeur intelligent à propriété partagée. Chaque copie incrémente un compteur, chaque destruction le décrémente, et l'objet est libéré quand le compteur tombe à zéro. Plusieurs primitives pointent ainsi vers le même matériau, et au jour 3, l'arbre d'accélération vers les mêmes objets que la liste."
    example: "Un std::shared_ptr<Sphere> se range sans conversion dans un std::shared_ptr<const Shape> : une sphère est une Shape."
  std::move:
    text: "Ne déplace rien à lui seul : il marque une variable comme « je n'en ai plus besoin ». Celui qui la reçoit peut alors récupérer son contenu au lieu de le copier."
    example: "shapes_.push_back(std::move(shape)) : l'adresse et le compteur passent dans la rangée, sans incrément."
  <utility>:
    text: "L'en-tête de la bibliothèque standard qui fournit std::move."
    example: "#include <utility>"
  HittablePtr:
    text: "Un alias de type, déclaré avec using : un nom court pour std::shared_ptr<const Hittable>. Le type ne change pas, seule l'écriture raccourcit."
    example: "std::vector<HittablePtr> objects_; se lit mieux que la version longue."
  throw:
    text: "Interrompt la fonction et remonte une exception jusqu'au premier appelant qui sait la traiter. Sans personne pour l'attraper, le programme s'arrête avec le message."
    example: "Plus sûr qu'un objet à moitié construit qui planterait bien plus loin."
  std::invalid_argument:
    text: "L'exception standard pour un argument refusé. Primitive la lève si on lui passe une forme ou un matériau nul."
    example: "La scène refuse de se construire, avec un message qui dit pourquoi."
  <stdexcept>:
    text: "L'en-tête des exceptions standard, dont std::invalid_argument et std::runtime_error."
    example: "Sans lui : « no member named invalid_argument in namespace std »."
  REQUIRE_THROWS_AS:
    text: "Vérifie qu'une expression lève bien une exception du type donné. Le test échoue si rien n'est levé, ou autre chose."
    example: "REQUIRE_THROWS_AS(r3d::Primitive(sphere, nullptr), std::invalid_argument)"
  std::make_shared:
    text: "Construit un objet et renvoie directement le std::shared_ptr qui le possède. C'est la seule façon dont R3D crée des objets de la scène : jamais de new."
    example: "std::make_shared<r3d::Sphere>(r3d::Point3{0, 0, -1}, 0.5) : une sphère, et son pointeur partagé."
  push_back:
    text: "Ajoute un élément à la fin d'un std::vector, qui s'agrandit tout seul. Ici, l'élément est un pointeur partagé : le copier fait monter son compteur d'un cran."
    example: "objects_.push_back(object); : la liste devient copropriétaire de l'objet."
  std::numeric_limits:
    title: "std::numeric_limits<double>::infinity()"
    text: "La valeur infinie d'un double, fournie par <limits>. Elle sert de borne haute de départ : tout impact réel est plus proche que l'infini."
    example: "r3d::Interval{0.0, INFINITE_DISTANCE} : aucune limite de distance vers l'avant."
  REQUIRE_FALSE:
    text: "La macro Catch2 qui vérifie qu'une condition est fausse. Si elle est vraie, le test échoue et affiche l'expression."
    example: "REQUIRE_FALSE(sphere.hit(ray, ANY_FORWARD).has_value()); : le rayon doit rater la sphère."
  explicit:
    text: "Placé devant un constructeur à un seul paramètre, interdit au compilateur de l'appeler tout seul pour convertir une valeur. On ne fabrique un générateur ou une caméra que si on l'a écrit en toutes lettres."
    example: "Sans explicit, Rng rng = 42; compilerait et créerait un générateur à partir d'un entier. Avec, il faut écrire Rng rng(42);"
  std::uint64_t:
    text: "Un entier sans signe sur exactement 64 bits, fourni par <cstdint>. C'est le type de la graine : la taille ne dépend ni du compilateur ni de la machine."
    example: "std::uint64_t seed = 42;"
  std::mt19937_64:
    title: "std::mt19937_64 : le Mersenne Twister"
    text: "Le moteur pseudo-aléatoire de <random> : une suite de nombres entiers sur 64 bits, entièrement déterminée par la graine. Rapide et de bonne qualité statistique."
    example: "Deux moteurs créés avec la graine 42 produisent exactement la même suite."
  std::uniform_real_distribution:
    text: "Transforme les entiers bruts du moteur en nombres à virgule répartis uniformément dans un intervalle. Ici [0, 1[ : 0 peut sortir, 1 jamais."
    example: "distribution_(engine_) donne par exemple 0.7316..."
  std::numbers::pi:
    text: "La constante π en double, fournie par <numbers> depuis C++20. Elle remplace les #define PI faits maison et M_PI, qui n'existe pas sous Windows."
    example: "degrés * std::numbers::pi / 180.0 : conversion en radians."
  std::tan:
    text: "La tangente d'un angle en radians, fournie par <cmath>. Elle relie le champ de vision à la hauteur du viewport."
    example: "std::tan(45° en radians) vaut 1 : un FOV de 90° donne un viewport de 2 de haut à 1 de distance."
  infinity():
    text: "La valeur infinie d'un double. Comme borne haute d'un intervalle, elle dit : aucune limite de distance, n'importe quel impact devant le rayon compte."
    example: "Interval{0.001, INFINITE_DISTANCE}"
  while:
    text: "Répète un bloc tant que la condition est vraie. Avec true, la boucle ne s'arrête que par un return à l'intérieur."
    example: "while (true) { ... return ...; } : on retire jusqu'à tomber dans la sphère unité."
  "true":
    text: "La valeur vraie d'un bool. Dans while (true), la condition ne devient jamais fausse : c'est le corps qui décide quand sortir."
  \r:
    title: "\\r : le retour chariot"
    text: "Ramène le curseur au début de la ligne sans en créer une nouvelle. Le message suivant écrase le précédent : la progression se met à jour sur place."
    example: "\"\\rLignes restantes : 42\" remplace la ligne précédente au lieu de s'empiler."
  ">=":
    title: ">= : plus grand ou égal"
    text: "Vrai si la valeur de gauche est plus grande que celle de droite, ou égale. Avec <=, il encadre un point dans une case, bords compris."
    example: "REQUIRE(p.x >= -2.0) : le point n'est pas à gauche de la case."
  "false":
    text: "La valeur « non » d'un bool. Ici, c'est la valeur par défaut de frontFace tant que setFaceNormal n'a pas tranché."
    example: "bool frontFace = false;"
  const Material*:
    title: "const Material* : un pointeur en lecture seule"
    text: "L'adresse d'un Material qu'on ne modifiera pas. L'impact désigne le matériau de l'objet touché sans le posséder ni le copier : ça ne coûte rien, même des millions de fois par rendu."
    example: "hit->material->scatter(...) suit l'adresse jusqu'au matériau et l'interroge."
  nullptr:
    text: "Le pointeur qui ne désigne rien. Un HitRecord tout neuf n'a pas encore de matériau, et Primitive refuse d'en recevoir un."
    example: "Primitive(sphere, nullptr) lève une exception. Suivre un nullptr fait planter le programme."
  <memory>:
    text: "L'en-tête de la bibliothèque standard qui fournit std::shared_ptr et std::make_shared."
    example: "Sans lui : « no member named shared_ptr in namespace std »."
  ": public":
    title: ": public : l'héritage"
    text: "La classe de gauche est une sorte de la classe de droite. Une Sphere est une Shape, un Metal est un Material : on peut les ranger et les utiliser derrière l'interface commune."
    example: "class Metal final : public Material"
  .get():
    text: "Donne l'adresse brute que garde un shared_ptr, sans toucher à son compteur. C'est ce qui permet à l'impact de désigner le matériau gratuitement."
    example: "rec.material = material_.get();"
  std::fabs:
    text: "La valeur absolue d'un nombre à virgule : -0.3 devient 0.3."
    example: "std::fabs(v.x) < EPSILON : x est proche de zéro, positif ou négatif."
  std::fmin:
    text: "Le plus petit de deux nombres à virgule. Ici, il empêche un cosinus de dépasser 1 à cause des arrondis."
    example: "std::fmin(1.0000000001, 1.0) donne 1.0."
  "1e-8":
    text: "Notation scientifique : 1 × 10⁻⁸, soit 0,00000001. Le seuil sous lequel une composante est considérée comme nulle."
  <optional>:
    text: "L'en-tête de la bibliothèque standard qui fournit std::optional et std::nullopt."
  ~Material():
    title: "~Material() : le destructeur"
    text: "La fonction appelée quand un matériau est détruit. Virtuelle, elle garantit qu'un Metal détruit via un pointeur vers Material est détruit en entier."
    example: "Sans virtual, le shared_ptr<const Material> ne détruirait que la partie Material."
  std::pow:
    text: "Élève un nombre à une puissance. Ici, (1 - cos θ) puissance 5 dans la formule de Schlick."
    example: "std::pow(0.5, 5.0) donne 0.03125."
  value():
    text: "Sort la valeur d'un std::optional. S'il est vide, le programme lève une exception au lieu de lire n'importe quoi."
    example: "hit.value() : le HitRecord, passé au matériau."
  <cmath>:
    text: "La boîte à outils mathématique de la bibliothèque standard : std::pow, std::sqrt, std::sin, std::cos, std::fabs."
  std::sin:
    text: "Le sinus d'un angle en radians. Le test s'en sert pour construire un rayon incliné et vérifier Snell-Descartes."
    example: "std::sin(0.5), avec 0.5 radian, soit environ 28,6°."
  std::cos:
    text: "Le cosinus d'un angle en radians. Avec std::sin, il place un rayon unitaire à l'angle voulu."
  "[material]":
    title: "[material] : le tag Catch2"
    text: "Une étiquette qui range le test dans une famille. On peut lancer seulement les tests des matériaux."
    example: "./build/r3d_tests \"[material]\""
  auto:
    text: "Laisse le compilateur déduire le type de la variable. On ne s'en sert que quand le type est déjà écrit sur la même ligne, ici dans make_shared<r3d::Lambertian>."
    example: "const auto ground = std::make_shared<r3d::Lambertian>(...) : ground est un std::shared_ptr<r3d::Lambertian>."
  continue:
    text: "Saute directement au tour de boucle suivant. Ici, la petite sphère qui chevaucherait la grosse sphère de métal n'est pas ajoutée."
  <iostream>:
    text: "L'en-tête de la bibliothèque standard qui fournit std::cout, la sortie où main écrit l'image."
  -DCMAKE_BUILD_TYPE=Release:
    text: "Fixe une variable CMake au moment de configurer. Ici, le mode Release : le compilateur optimise, le rendu va plusieurs fois plus vite qu'en Debug."
    example: "Sans elle, le CMakeLists.txt choisit Debug et la scène finale prend plusieurs minutes."
  Release:
    text: "Le mode de compilation optimisé. Les erreurs sont plus difficiles à suivre, mais le rendu est beaucoup plus rapide."
codeNotes:
  s01-core:
    notes:
      "1": "La bibliothèque du moteur, compilée une fois et branchée sur le programme et sur les tests. Elle passe de trois à dix fichiers aujourd'hui."
      "2": "La caméra, déménagée de render/ vers son propre dossier quand elle prend des réglages."
      "3": "La sphère, seule forme du jour. Elle ne connaît que shape.h, jamais les matériaux."
      "5": "L'intégrateur de debug, qui colore chaque impact par sa normale."
      "6": "Le path tracing : la récursion et la profondeur de rebond ne vivent qu'ici."
      "8": "Les trois matériaux tiennent dans un seul fichier : chacun n'est qu'une règle de rebond de quelques lignes."
      "9": "La boucle sur les pixels quitte main.cc. Elle ne sait pas comment la lumière est calculée."
      "10": "La liste de tous les objets de la scène. hittable.h n'a pas de .cc : l'interface et la fiche d'impact ne contiennent rien à compiler à part."
      "11": "Une forme et son matériau, côte à côte. C'est elle qui supprime le besoin d'une déclaration anticipée."
    steps:
      - lines: "2-3"
        title: "Les formes et la caméra"
        text: "La caméra dans son dossier, et la sphère qui ne sait rien de la matière."
      - lines: "4-7"
        title: "Ce qui existait, et la lumière"
        text: "L'image et l'écriture du jour 1, plus les deux intégrateurs qui calculent la couleur d'un rayon."
      - lines: "8-11"
        title: "Matériaux, rendu, scène"
        text: "Les règles de rebond, la boucle sur les pixels, et ce qui assemble formes et matériaux."
  s01-tests:
    notes:
      "1": "Le programme de test, qui reçoit un fichier de test par module."
      "5": "Les tests de la sphère : touchée, ratée, sphère derrière la caméra, rayon parti de l'intérieur."
      "6": "Les tests de la scène : la liste garde le plus proche, et une Primitive refuse une forme ou un matériau manquant."
      "7": "Les tests des matériaux : où repart le rayon, et combien de lumière il perd."
  s02-main:
    notes:
      "1": "La racine carrée, pour tirer les distances d'impact du discriminant."
      "2": "La sortie standard, où l'image est écrite."
      "3": "Le type qui dit « une distance, ou rien ». C'est ce que renvoie le test d'impact."
      "5": "main assemble tout le projet : il inclut l'image, l'écriture du fichier, le rayon, les vecteurs et la caméra."
      "11": "Ces fonctions de travail n'existent que dans main.cc. Elles sont jetables et ne doivent pas déborder sur le reste du projet."
      "13": "Le test d'impact renvoie une distance le long du rayon, ou rien si le rayon rate la sphère."
      "16": "La flèche qui va de l'origine du rayon vers le centre de la sphère : le oc de la formule."
      "17": "Le coefficient a = D·D. Le produit scalaire d'un vecteur avec lui-même, c'est sa longueur au carré, sans racine."
      "18": "Le h de la forme réduite : D·oc. Il remplace b et fait disparaître les facteurs 2 et 4."
      "19": "Le coefficient c : positif si l'origine est hors de la sphère, négatif si elle est dedans."
      "21": "Le discriminant réduit. Son signe est celui du vrai discriminant : il suffit pour savoir combien de points de contact existent."
      "22": "Négatif : aucun point de contact, le rayon passe à côté. La réponse est non, on s'arrête avant toute racine carrée."
      "23": "On renvoie la boîte vide : pas d'impact."
      "25": "La plus petite des deux racines. Avec a positif, le signe moins donne toujours le point d'entrée, celui qu'on voit en premier."
      "26": "Une distance négative ou nulle tombe derrière l'œil. Sans ce test, une sphère dans le dos de la caméra s'afficherait quand même."
      "29": "Le rayon touche la sphère devant lui : on renvoie la distance."
      "32": "Le ciel du jour 1, sorti dans sa propre fonction pour que rayColor reste lisible."
      "33": "La direction ramenée à une longueur de 1, pour que sa hauteur y aille de -1 à 1."
      "35": "La hauteur convertie en un mélange de 0 (horizon) à 1 (zénith)."
      "38": "Un dégradé : blanc en bas, bleu en haut, mélangés selon la hauteur du rayon."
      "41": "La couleur d'un rayon. Elle se lit comme une phrase : touché, rouge, sinon le ciel."
      "42": "Une sphère de rayon 0.5, une unité devant l'œil. La caméra regarde vers -z, d'où le -1."
      "44": "Le rayon a-t-il touché ? La distance elle-même ne sert pas encore, seule la réponse oui ou non compte."
      "45": "Une couleur inventée : tout impact est rouge. La section suivante la remplace par une couleur calculée."
      "47": "Pas d'impact : le rayon part vers le ciel."
      "50": "Fin des fonctions privées à main.cc. Le commentaire rappelle quelle accolade se ferme ici."
      "53": "La caméra du jour 1 : 400 pixels de large, format 16/9."
      "54": "L'image prend sa taille de la caméra, qui a déjà calculé la hauteur arrondie."
      "57": "Les lignes de haut en bas, dans l'ordre où le fichier s'écrit."
      "59": "Un rayon par pixel, qui passe par le centre de la case."
      "60": "La couleur du rayon devient la couleur du pixel."
      "64": "L'image entière part sur la sortie standard. On la redirige vers un fichier au lancement."
    steps:
      - lines: "1-9"
        title: "Ce dont l'étape a besoin"
        text: "La racine carrée, la sortie, le type « une valeur ou rien », et un module de chaque étage du projet."
      - lines: "11-30"
        title: "Le test d'impact"
        text: "Trois coefficients, le discriminant comme réponse oui ou non, puis la plus petite distance, à condition qu'elle soit devant l'œil."
      - lines: "32-39"
        title: "Le ciel"
        text: "Le dégradé du jour 1, rangé dans sa propre fonction."
      - lines: "41-48"
        title: "Touché ou pas"
        text: "rayColor pose la question à la sphère : rouge si touché, ciel sinon."
      - lines: "52-66"
        title: "La boucle de rendu"
        text: "Inchangée depuis hier : un rayon par pixel, une couleur par rayon, puis l'écriture du fichier."
  s03-raycolor:
    notes:
      "2": "Le centre est nommé une fois : il sert maintenant deux fois, pour le test d'impact et pour la normale."
      "3": "La distance d'impact, ou rien. Cette fois, on va s'en servir."
      "5": "Le rayon a touché : la distance existe, on peut la lire."
      "6": "Le point touché, t pas le long du rayon."
      "7": "La flèche du centre vers le point mesure le rayon de la sphère, 0.5. Diviser par 0.5 la ramène à une longueur de 1, sans racine carrée."
      "8": "Chaque composante passe de [-1, 1] à [0, 1] : une couleur affichable. Rouge vers la droite, vert vers le haut, bleu vers la caméra."
      "10": "Pas d'impact : le ciel, comme avant."
  s04-interval-h:
    notes:
      "5": "Un intervalle, ce sont deux bornes et rien d'autre à protéger : une simple struct, tout est visible."
      "6": "La borne basse. Pour le rendu, elle vaudra 0.001 et non 0, pour ignorer les impacts collés à la surface d'où part le rayon."
      "7": "La borne haute. La liste la fera descendre à chaque impact trouvé, pour ne plus chercher au-delà du plus proche."
      "9": "Le nombre est-il dans l'intervalle, bornes comprises ? const : la question ne modifie pas l'intervalle."
      "10": "Les deux comparaisons doivent être vraies en même temps : au-dessus du min et en dessous du max."
      "12": "La même question, bornes exclues. C'est celle que pose la sphère : un impact pile à t_min est rejeté."
      "13": "Des inégalités strictes : un nombre égal à une borne ne passe pas."
    steps:
      - lines: "1-3"
        title: "Préparer le fichier"
        text: "Un header inclus une seule fois, rangé sous le préfixe r3d."
      - lines: "5-7"
        title: "Deux bornes"
        text: "Le minimum et le maximum de la plage de distances, rangés ensemble pour ne jamais les inverser."
      - lines: "9-14"
        title: "Deux questions"
        text: "Un nombre est-il dans la plage ? Bornes comprises pour contains, exclues pour surrounds."
  s04-shape-h:
    notes:
      "3": "Pour pouvoir répondre « une fiche, ou rien » quand on demande à une forme si elle est touchée."
      "5": "La question prend une plage de distances : l'interface a besoin du type Interval."
      "11": "La fiche d'impact de la surface : tout ce que la forme touchée a à dire. Un paquet de données, donc une struct. Pas de matériau, jamais."
      "12": "Où le rayon a touché, dans l'espace."
      "13": "La normale au point d'impact, déjà orientée contre le rayon par setFaceNormal."
      "14": "La distance le long du rayon. C'est elle que la liste compare pour garder le plus proche."
      "15": "Le rayon arrive-t-il de l'extérieur ? Le verre en aura besoin pour savoir s'il entre ou s'il sort."
      "17": "La fiche oriente elle-même sa normale : la forme lui donne la normale sortante, et le rayon pour savoir d'où il vient."
      "19": "Le test de la section 03 : si le rayon et la normale sortante se tournent le dos, le rayon arrive de dehors."
      "21": "De dehors : la normale sortante pointe déjà contre le rayon, on la garde."
      "23": "De dedans : on la retourne, pour qu'elle pointe toujours vers le rayon."
      "28": "Le contrat que signe toute forme. Il n'a pas de données, seulement une question."
      "30": "Détruire une forme vue comme une Shape doit passer par son vrai destructeur. Sans virtual, la partie Sphere serait oubliée."
      "31": "La question du contrat. virtual : la réponse est celle du vrai type de l'objet, choisie à l'exécution. Elle renvoie une fiche ou rien."
      "33": "La plage passée par valeur : deux nombres, moins cher à copier qu'à désigner. const : répondre ne modifie pas la forme. = 0 : pas de réponse par défaut, chaque forme doit fournir la sienne."
    steps:
      - lines: "1-7"
        title: "Ce que le contrat utilise"
        text: "Une boîte « valeur ou rien », l'intervalle, le rayon et les vecteurs : tout ce qui apparaît dans la question et dans la fiche."
      - lines: "11-15"
        title: "La fiche de la surface"
        text: "Quatre champs : le point, la normale, la distance, et le côté d'où vient le rayon."
      - lines: "17-25"
        title: "Orienter la normale"
        text: "Le calcul de la section 03 vit sur la fiche : un produit scalaire décide si la normale sortante doit être retournée."
      - lines: "28-34"
        title: "Le contrat"
        text: "Une classe sans données, avec une seule question obligatoire et un destructeur virtuel pour que la destruction suive la vraie nature de l'objet."
  s04-sphere-h:
    notes:
      "3": "La sphère signe le contrat Shape : elle a besoin de le connaître, et la fiche d'impact vient avec. Aucun header de matériau."
      "7": "Une sphère est une Shape : elle se rangera dans la liste comme n'importe quelle forme. final : personne n'en dérive."
      "9": "Une sphère se construit avec un centre et un rayon, rien d'autre. Le corps est dans le .cc."
      "11": "La réponse de la sphère à la question du contrat, même signature mot pour mot."
      "13": "override : si la signature dérive de celle de Shape, la compilation échoue au lieu de créer une méthode de plus."
      "16": "Le centre, privé : une fois construite, la sphère ne bouge plus."
      "17": "Le rayon, privé lui aussi : le constructeur garantit qu'il n'est jamais négatif, personne ne peut le changer ensuite."
    steps:
      - lines: "1-5"
        title: "Connaître le contrat"
        text: "La sphère inclut l'interface qu'elle va signer, et la fiche d'impact qui va avec."
      - lines: "7-13"
        title: "Signer le contrat"
        text: "Une sphère est une Shape : un constructeur, et sa réponse à la question intersect, vérifiée par override."
      - lines: "15-18"
        title: "Ce qu'elle garde pour elle"
        text: "Un centre et un rayon, privés : une fois construite, la sphère ne change plus."
  s04-sphere-cc:
    notes:
      "3": "Pour la racine carrée du discriminant."
      "7": "Le constructeur, déclaré dans le header, écrit ici."
      "8": "Le centre et le rayon sont rangés dès la naissance de la sphère."
      "9": "Un rayon négatif n'a pas de sens géométrique. On le ramène à 0 : on y revient à la fin de la section 07."
      "14": "La réponse de la sphère au contrat. Le préfixe Sphere:: dit à quelle classe appartient cette fonction."
      "17": "Le vecteur de l'origine du rayon vers le centre, comme dans hitSphere de la section 02."
      "18": "Les trois coefficients de l'équation du second degré, dans la forme simplifiée avec h au lieu de b."
      "22": "Le discriminant dit combien de fois le rayon croise la sphère : aucune, une, ou deux."
      "23": "Négatif : le rayon passe à côté."
      "24": "Rien à signaler : pas de fiche."
      "27": "Calculée seulement maintenant qu'on sait le discriminant positif : sa racine existe."
      "28": "L'entrée dans la sphère, la plus petite distance."
      "29": "La sortie. On ne s'en servira que si l'entrée est hors de la plage."
      "31": "On part du principe que l'entrée est la bonne."
      "32": "L'entrée est hors de la plage : derrière l'origine du rayon, trop près, ou plus loin que le plus proche déjà trouvé."
      "33": "La sortie aussi : la sphère n'a rien à offrir dans cette plage."
      "36": "La sortie est dans la plage : c'est le cas où l'origine du rayon est dans la sphère. Le verre en aura besoin."
      "39": "Une fiche vide, avec ses valeurs par défaut, qu'on remplit champ par champ."
      "41": "Le point d'impact, au bout du rayon à la distance retenue."
      "42": "La normale sortante : du centre vers le point, divisée par le rayon pour mesurer 1 sans racine carrée."
      "44": "La fiche décide de quel côté vient le rayon et oriente la normale."
      "45": "La fiche complète, rangée dans la boîte « valeur ou rien ». Aucune trace de matériau : la sphère ne sait pas ce qu'elle porte."
    steps:
      - lines: "7-12"
        title: "Construire"
        text: "Ranger le centre et le rayon, et refuser un rayon négatif."
      - lines: "17-25"
        title: "Le rayon croise-t-il la sphère ?"
        text: "Les coefficients de l'équation, puis le discriminant : négatif, on s'arrête sans rien renvoyer."
      - lines: "27-37"
        title: "Choisir la racine"
        text: "L'entrée si elle est dans la plage, sinon la sortie, sinon rien."
      - lines: "39-45"
        title: "Remplir la fiche"
        text: "La distance, le point, la normale orientée : tout ce que le rendu lira."
  s04-hittable-list-h:
    notes:
      "3": "Pour std::shared_ptr, le pointeur à propriété partagée."
      "4": "Pour std::vector, la rangée qui contiendra les pointeurs."
      "6": "La liste ne connaît que le contrat Shape : scene dépend de geometry, jamais l'inverse."
      "10": "Une classe concrète, sans interface : elle n'a pas encore de deuxième cas. Hittable naîtra à la section 07."
      "12": "Ajouter une forme : le pointeur est pris par valeur, la liste en prend possession."
      "14": "La question posée à toute la scène : quelle est la première forme que ce rayon touche ?"
      "18": "Une rangée de pointeurs, pas d'objets : une sphère et un futur triangle n'ont pas la même taille, leurs adresses si. const : la liste lit les formes, ne les modifie jamais."
    steps:
      - lines: "1-6"
        title: "Les outils"
        text: "Les pointeurs partagés, la rangée qui les contient, et le contrat des formes."
      - lines: "10-15"
        title: "Ajouter, interroger"
        text: "On peut lui confier des formes, et lui demander le premier impact d'un rayon."
      - lines: "17-19"
        title: "Des adresses, pas des objets"
        text: "Une rangée de pointeurs partagés vers des formes constantes : des objets de tailles différentes, désignés par des adresses de même taille."
  s04-hittable-list-cc:
    notes:
      "3": "Pour std::move."
      "7": "Le paramètre est une copie qui appartient à add : elle peut la vider."
      "8": "std::move transfère l'adresse et le compteur dans la rangée, sans copie. Ça n'arrive qu'à la construction de la scène, jamais pendant le rendu."
      "11": "Interroger chaque forme, et garder la plus proche."
      "14": "La fiche du plus proche. Elle démarre vide : tant qu'aucune forme n'est touchée, la réponse est « rien »."
      "15": "La distance du plus proche, le t_proche de la formule. Elle démarre à la borne haute et ne fera que diminuer."
      "17": "Chaque forme de la scène, lue sur place : le & évite de copier le pointeur, donc de toucher au compteur, à chaque tour."
      "18": "La plage resserrée : de la borne basse d'origine jusqu'au plus proche trouvé. Une forme plus loin sera rejetée par son propre calcul."
      "20": "La question du contrat, posée à la forme pointée. Ce sera la réponse de la sphère si c'est une sphère, choisie à l'exécution."
      "21": "Une réponse dans la plage resserrée est forcément plus proche que tout ce qu'on a déjà vu : pas besoin de comparer."
      "22": "Cette fiche devient la meilleure."
      "23": "Et sa distance devient la nouvelle borne : l'intervalle rétrécit."
      "26": "Le plus proche, ou rien si aucune forme n'a été touchée."
    steps:
      - lines: "7-9"
        title: "Ajouter"
        text: "Transférer le pointeur dans la rangée : la liste devient copropriétaire de la forme."
      - lines: "11-15"
        title: "Partir de la plage entière"
        text: "Aucun impact encore, et une distance du plus proche égale à la borne haute."
      - lines: "17-25"
        title: "Interroger chaque forme"
        text: "Chaque forme reçoit une plage qui s'arrête au plus proche connu. Si elle répond, elle devient la plus proche et la plage rétrécit."
      - lines: "26-26"
        title: "Répondre"
        text: "La fiche de la première forme touchée, ou rien."
  s04-main-cc:
    notes:
      "2": "Nouveau : pour la valeur infinie d'un double, la borne haute de départ."
      "3": "Nouveau : pour std::make_shared, qui crée les sphères de la scène."
      "6": "Nouveau : la sphère est maintenant un objet, et non plus une fonction de main.cc."
      "10": "Nouveau : la liste, rangée dans scene/, remplace l'appel direct à hitSphere."
      "14": "Nouveau : l'infini reçoit un nom une fois pour toutes, plutôt que de répéter la formule à chaque appel."
      "17": "Inchangé : le ciel, quand le rayon ne touche rien."
      "26": "Ce qui change : rayColor reçoit le monde. Elle ne connaît pas les sphères, seulement la liste et sa réponse."
      "27": "Par référence constante : on prête le monde en lecture, sans le copier."
      "28": "Une seule question pour toute la scène : quelle est la première chose que ce rayon touche ?"
      "29": "Pour l'instant, toute distance vers l'avant compte, de 0 à l'infini. Le 0.001 viendra avec les rebonds."
      "30": "Une forme a été touchée : on colore par sa normale, comme à la section 03."
      "31": "La normale vient maintenant de la fiche, déjà orientée contre le rayon."
      "39": "Nouveau : la scène, une liste vide qu'on remplit."
      "40": "La petite sphère, créée directement dans son pointeur partagé et confiée à la liste. Un temporaire : il est transféré, pas copié."
      "42": "Le sol : une sphère de rayon 100 dont le sommet affleure sous la petite. Vue d'ici, elle passe pour un plan."
      "52": "Inchangé, à un détail près : chaque pixel demande sa couleur au monde."
    steps:
      - lines: "1-10"
        title: "Les inclusions"
        text: "Trois nouvelles : l'infini, les pointeurs partagés, la sphère et la liste."
      - lines: "12-24"
        title: "L'infini et le ciel"
        text: "Une constante nommée pour la borne haute, et le ciel inchangé."
      - lines: "26-34"
        title: "La couleur demande au monde"
        text: "rayColor ne connaît plus de sphère : elle interroge la liste et colore par la normale de la fiche."
      - lines: "39-43"
        title: "Construire la scène"
        text: "Deux sphères dans une liste : la petite, et le sol."
      - lines: "45-57"
        title: "Rendre"
        text: "La boucle de la section précédente, qui passe désormais le monde à rayColor."
  s04-sphere-test:
    notes:
      "4": "Pour la valeur infinie, borne haute de la plage de test."
      "7": "Seule la sphère est testée ici : la liste a son propre fichier."
      "15": "La plage qu'utilisera le rendu : vers l'avant, au-delà de 0.001. Les tests vérifient la sphère dans les conditions réelles."
      "22": "Une sphère de rayon 1 à 5 unités devant l'origine, sur l'axe du rayon."
      "24": "Le rayon part de l'origine et regarde vers -z, droit sur la sphère."
      "26": "On pose la question du contrat directement à la sphère."
      "29": "Il touche la face avant à 5 - 1 = 4."
      "30": "Il arrive de l'extérieur."
      "31": "Au point touché, la normale pointe vers l'origine du rayon, sur +z."
      "37": "Le même rayon, tourné vers le haut : il passe loin de la sphère."
      "39": "Pas de fiche du tout."
      "43": "La sphère est maintenant à +5, derrière le rayon qui regarde vers -z."
      "47": "Les deux racines sont négatives, hors de la plage : rien. C'est surrounds qui fait ce travail."
      "54": "Une sphère de rayon 2 centrée sur l'origine du rayon : le rayon part de dedans."
      "56": "Il part vers +x."
      "61": "La racine proche est négative, derrière : c'est la lointaine qui est gardée. Il ressort à 2, la valeur du rayon."
      "62": "Il arrive de l'intérieur."
      "63": "La normale sortante pointerait vers +x. Retournée, elle pointe contre le rayon : -1."
    steps:
      - lines: "1-17"
        title: "Les outils et la plage"
        text: "Catch2, la sphère, et la plage de distances qu'utilisera le rendu."
      - lines: "19-32"
        title: "Touchée de face"
        text: "Un rayon droit sur la sphère : la bonne distance, la face avant, une normale tournée vers le rayon."
      - lines: "34-48"
        title: "Ratée, ou derrière"
        text: "Un rayon qui passe à côté, une sphère dans le dos : pas de fiche dans les deux cas."
      - lines: "50-64"
        title: "Touchée de l'intérieur"
        text: "La racine lointaine est gardée, frontFace est faux et la normale est retournée."
  s04-scene-test:
    notes:
      "5": "Pour std::make_shared, qui fabrique les sphères du test."
      "9": "Le module testé ici : la liste de la scène."
      "17": "La même plage que pour la sphère : celle du rendu."
      "19": "Une petite fabrique : une sphère de rayon 1 sur l'axe, à la profondeur z. Le test se lit sans bruit."
      "20": "Elle renvoie un shared_ptr<Sphere> : la conversion vers shared_ptr<const Shape> se fera toute seule dans add."
      "30": "Trois sphères ajoutées dans le désordre : la plus loin n'est pas la dernière, la plus proche n'est pas la première."
      "31": "La plus proche, à -4, ajoutée en deuxième."
      "37": "On interroge la liste entière, pas une sphère."
      "39": "Le bon résultat est la face avant de la sphère à -4, de rayon 1 : 3. L'ordre d'ajout ne change rien."
    steps:
      - lines: "1-24"
        title: "Les outils"
        text: "Catch2, la sphère, la liste, la plage du rendu et une fabrique de sphères."
      - lines: "26-40"
        title: "Le plus proche gagne"
        text: "Trois sphères dans le désordre : la liste renvoie la plus proche, quel que soit l'ordre d'ajout."
  s05-rng-h:
    notes:
      "3": "Les entiers de taille fixe, pour une graine qui fait 64 bits sur toutes les machines."
      "4": "La bibliothèque de hasard du C++ : un moteur qui produit la suite, une distribution qui la met en forme."
      "8": "Une classe et pas un struct : l'état du générateur est privé, on ne le touche qu'en tirant un nombre."
      "10": "La graine est obligatoire. Pas de générateur sans valeur de départ connue, donc pas d'image impossible à reproduire."
      "12": "Un nombre dans [0, 1[. Pas de const : chaque tirage fait avancer la suite, c'est une modification du générateur."
      "13": "Un nombre entre deux bornes, construit à partir du précédent : on étire [0, 1[ à la largeur voulue, puis on le décale."
      "14": "max - min donne la largeur de l'intervalle. Avec min = -1 et max = 1, uniform() = 0.75 donne 0.5."
      "18": "Le moteur, un Mersenne Twister 64 bits. Toute la suite découle de la graine reçue par le constructeur."
      "19": "La mise en forme : nombres à virgule uniformes entre 0 et 1. Les bornes sont données directement dans la déclaration, il n'y a rien à faire dans le constructeur."
    steps:
      - lines: "1-6"
        title: "Ce que le générateur utilise"
        text: "Des entiers de taille fixe pour la graine, la bibliothèque <random> pour le reste."
      - lines: "8-15"
        title: "Deux questions publiques"
        text: "Une graine obligatoire à la construction, puis deux façons de tirer : entre 0 et 1, ou entre deux bornes."
      - lines: "17-21"
        title: "L'état caché"
        text: "Un moteur qui produit la suite, une distribution qui la transforme en nombres à virgule. Personne d'autre n'y touche."
  s05-camera-h:
    notes:
      "4": "La caméra doit connaître le générateur : sampleRay en reçoit un pour tirer sa position dans la case."
      "9": "Tous les réglages de la caméra dans un seul paquet. Chaque valeur est nommée là où on la règle, impossible d'inverser deux nombres."
      "10": "Chaque réglage a une valeur par défaut : CameraSettings{} décrit une caméra complète, celle du jour 1."
      "12": "Le champ de vision vertical en degrés. 90° redonne exactement le viewport du jour 1 : 2 de haut à 1 de distance."
      "13": "La position de l'œil. Par défaut l'origine, comme au jour 1."
      "14": "Le point visé. Par défaut droit devant, vers -z. Sa distance à l'œil donnera aussi la focale."
      "15": "La verticale du monde. Elle sert seulement à trouver la droite de la caméra, elle n'a pas besoin d'être perpendiculaire à la visée."
      "20": "Le constructeur prend les réglages en lecture, sans copie. explicit : on ne transforme pas des réglages en caméra sans l'écrire."
      "25": "Le rayon exact par le centre de la case. Il reste pour les tests, qui ont besoin d'un résultat sans hasard."
      "26": "Le rayon vers un point tiré au hasard dans la case. Rng& : le tirage modifie le générateur de l'appelant. const : la caméra, elle, ne change pas."
    steps:
      - lines: "1-5"
        title: "Les dépendances"
        text: "Rayon, vecteurs, et maintenant le générateur."
      - lines: "9-16"
        title: "Les réglages"
        text: "Six valeurs nommées, chacune avec sa valeur par défaut. Celles par défaut reproduisent la caméra du jour 1."
      - lines: "18-26"
        title: "Le contrat"
        text: "Un constructeur qui prend les réglages, deux tailles, et deux questions : le rayon central exact, et un rayon au hasard dans la case."
      - lines: "28-35"
        title: "Ce qui est calculé une fois"
        text: "Les mêmes données privées qu'au jour 1. Seule leur façon d'être calculées change."
  s05-camera-cc:
    notes:
      "3": "Pour la tangente, qui relie le champ de vision à la hauteur du viewport."
      "4": "Pour la constante π, nécessaire à la conversion des degrés en radians."
      "21": "Un seul paramètre maintenant : le paquet de réglages, lu sans copie."
      "25": "L'œil n'est plus forcément à l'origine : il est où les réglages le placent."
      "27": "Les fonctions trigonométriques travaillent en radians. Un tour fait 360° ou 2π, d'où le facteur π / 180."
      "29": "La focale est la distance de l'œil au point visé : le viewport passe exactement par lookAt."
      "31": "La hauteur du viewport se déduit de l'angle : la moitié de la hauteur, divisée par la focale, vaut la tangente du demi-angle. C'est la formule du jour 1 prise dans l'autre sens."
      "33": "Comme au jour 1 : le rapport des pixels réels, après arrondi de la hauteur, pour que chaque case reste carrée."
      "38": "w pointe vers l'arrière de la caméra : de la cible vers l'œil. La caméra regarde donc vers -w, comme elle regardait vers -z."
      "40": "La droite est perpendiculaire à la verticale du monde et à l'arrière : un produit vectoriel. On normalise, car up et w ne sont pas forcément perpendiculaires."
      "41": "Le haut de la caméra, perpendiculaire à l'arrière et à la droite. Déjà de longueur 1 : w et u le sont et sont perpendiculaires."
      "43": "Le bord du haut du viewport suit la droite de la caméra, plus forcément l'axe x."
      "44": "L'image se remplit de haut en bas, le monde monte vers le haut. Le même signe moins qu'au jour 1, sinon l'image sort à l'envers."
      "45": "Le bord gauche du viewport, parcouru de haut en bas."
      "47": "Inchangé : un pas d'une case vers la droite, puis un pas vers le bas."
      "50": "Le centre du viewport est à une focale devant l'œil, donc dans la direction -w."
      "55": "Inchangé : le centre de la première case, un demi-pas en dedans du coin haut gauche."
      "65": "La nouvelle question : un rayon vers un point au hasard dans la case (i, j), pas forcément son centre."
      "66": "Un décalage entre -0.5 et 0.5 case. Ajouté au centre, il couvre toute la case et jamais la voisine."
      "67": "Deux tirages sur deux lignes : l'ordre est garanti, la même graine donne toujours le même point."
      "68": "Une position fractionnaire dans la grille. i = 3 et un décalage de 0.2 donnent 3.2 : un peu à droite du centre de la quatrième case."
      "70": "La même marche dans le damier que rayForPixel, avec des pas qui ne sont plus entiers."
      "73": "La direction n'est pas normalisée : à t = 1, le rayon tombe sur le point tiré, dans le viewport. Le test s'en sert."
    steps:
      - lines: "1-19"
        title: "Les outils"
        text: "La tangente et π pour l'angle de vue, et la hauteur d'image du jour 1, inchangée."
      - lines: "21-36"
        title: "La taille du viewport"
        text: "L'œil se place où disent les réglages. La focale est sa distance à la cible, et l'angle de vue donne la hauteur du viewport."
      - lines: "38-41"
        title: "Le repère de la caméra"
        text: "Arrière, droite, haut : trois flèches perpendiculaires, obtenues avec deux produits vectoriels."
      - lines: "43-56"
        title: "La grille, orientée"
        text: "La même construction qu'au jour 1, mais les bords du viewport suivent le repère de la caméra au lieu des axes du monde."
      - lines: "58-63"
        title: "Le rayon central"
        text: "Inchangé. Il sert aux tests."
      - lines: "65-75"
        title: "Un rayon au hasard dans la case"
        text: "Deux décalages tirés entre -0.5 et 0.5 transforment le centre en un point quelconque de la case."
  s05-camera-test:
    notes:
      "8": "L'aide qui suit n'existe que dans ce fichier de test."
      "10": "Une caméra par défaut, sauf la taille de l'image. Les tests ne règlent que ce qui les concerne."
      "12": "Toutes les valeurs par défaut : œil à l'origine, visée vers -z, 90°."
      "22": "Le même test qu'au jour 1. Seule la façon de créer la caméra change."
      "31": "Le test du jour 1 qui vérifiait le centre de la première case. Il garde exactement ses valeurs : les réglages par défaut doivent redonner la même caméra."
      "34": "Image 4 × 2, viewport 4 × 2 : chaque case mesure 1 × 1, les centres se calculent de tête."
      "42": "Une image carrée de 101 pixels : la case (50, 50) est exactement au milieu."
      "43": "Un œil placé n'importe où, pour que le test ne passe pas par chance sur les axes."
      "47": "Le rayon du pixel central doit partir droit vers la cible."
      "50": "La direction attendue : de l'œil vers la cible, ramenée à une longueur de 1."
      "52": "Deux flèches de longueur 1 dont le produit scalaire vaut 1 pointent exactement dans le même sens."
      "59": "Une graine fixe : le test tire toujours les mêmes cent points, et un échec se reproduit."
      "60": "Cent tirages : un seul point hors de la case suffit à faire échouer le test."
      "62": "À t = 1, le rayon tombe dans le viewport, sur le point tiré."
      "63": "La première case va de x = -2 à x = -1, et de y = 0 à y = 1. Le point doit rester dans ce carré."
    steps:
      - lines: "1-6"
        title: "Ce dont le test a besoin"
        text: "Catch2, ses comparateurs de nombres à virgule, et la caméra."
      - lines: "8-18"
        title: "Une aide locale"
        text: "settingsFor fabrique des réglages par défaut avec une taille d'image donnée."
      - lines: "20-39"
        title: "Les tests du jour 1, adaptés"
        text: "La hauteur d'image, et le centre de la première case. Les valeurs attendues ne bougent pas : la nouvelle caméra doit se comporter comme l'ancienne."
      - lines: "41-54"
        title: "La caméra vise la cible"
        text: "Un œil déplacé, une cible à l'origine : le rayon du pixel central doit pointer droit sur elle."
      - lines: "56-68"
        title: "Le hasard reste dans la case"
        text: "Cent rayons échantillonnés pour la première case, et aucun ne doit en sortir."
  s05-sky-h:
    notes:
      "3": "Le ciel ne dépend que du rayon : aucune scène, aucun objet."
      "8": "inline : trois lignes appelées pour chaque rayon perdu, que le compilateur peut recopier sur place, sans appel de fonction."
      "9": "On normalise : seule la direction compte, pas la longueur du rayon."
      "10": "y va de -1 à 1, a va de 0 à 1 : 0 tout en bas, 1 tout en haut."
      "13": "Le mélange linéaire : blanc en bas, bleu en haut, un dégradé entre les deux."
    steps:
      - lines: "1-4"
        title: "Les dépendances"
        text: "Le rayon et les vecteurs, rien d'autre."
      - lines: "8-14"
        title: "Le dégradé"
        text: "Le ciel du jour 1, sorti de main et rangé avec ceux qui décident de ce que voit un rayon perdu."
  s05-normals-h:
    notes:
      "5": "L'intégrateur interroge la scène : integrator dépend de scene, jamais l'inverse."
      "9": "Une classe concrète, sans parent : il n'y a encore qu'un intégrateur, donc pas d'interface."
      "11": "radiance : la lumière qui arrive le long de ce rayon. Le nom vient de pbrt."
      "12": "La scène est lue sans copie. Le const en bout de ligne promet que calculer une couleur ne modifie pas l'intégrateur."
    steps:
      - lines: "1-5"
        title: "Les dépendances"
        text: "Rayon, couleur, et la liste d'objets à interroger."
      - lines: "9-13"
        title: "Une seule question"
        text: "Quelle couleur voit ce rayon dans cette scène ?"
  s05-normals-cc:
    notes:
      "1": "Chaque .cc inclut son propre header en premier : on vérifie qu'il se suffit à lui-même."
      "4": "Pour le résultat du test d'intersection, qui peut être vide."
      "6": "Le ciel, pour les rayons qui ne touchent rien."
      "13": "Une distance infinie : comme borne haute, elle accepte n'importe quel impact devant le rayon."
      "16": "On cherche l'impact le plus proche entre 0 et l'infini."
      "18": "Rien touché : le rayon voit le ciel."
      "20": "Visualisation de débogage : la normale va de -1 à 1, on la ramène entre 0 et 1 pour en faire une couleur."
    steps:
      - lines: "1-6"
        title: "Les outils"
        text: "La distance infinie, le résultat optionnel et le ciel."
      - lines: "10-21"
        title: "L'ancien rayColor"
        text: "Une question à la scène : une sphère touchée prend la couleur de sa normale, sinon c'est le ciel."
  s05-renderer-h:
    notes:
      "3": "Pour le type de la graine, un entier de 64 bits."
      "5": "La caméra, depuis son nouveau dossier : le renderer lui demande des rayons, rien d'autre."
      "7": "L'intégrateur des normales, par son type concret. C'est la ligne qui devra changer au deuxième intégrateur."
      "8": "La scène, que le renderer ne lit pas lui-même : il la transmet à l'intégrateur."
      "12": "Les réglages du rendu, à part de ceux de la caméra : combien de rayons par pixel, quelle graine."
      "13": "10 échantillons par défaut : assez pour itérer vite. On montera à 100 pour le rendu final."
      "14": "La graine du rendu. La même graine redonne la même image, au bit près."
      "17": "Toute l'API du module : une caméra, une scène, un intégrateur, des réglages, et une image en sortie. Tout est reçu en lecture."
    steps:
      - lines: "1-8"
        title: "Les dépendances"
        text: "La caméra, l'image, l'intégrateur et la scène : les quatre choses que le renderer relie."
      - lines: "12-15"
        title: "Les réglages"
        text: "Nombre d'échantillons et graine, avec des valeurs par défaut."
      - lines: "17-20"
        title: "Une seule fonction"
        text: "render prend tout ce qu'il faut et rend une image complète."
  s05-renderer-cc:
    notes:
      "3": "Pour std::clog, la sortie d'erreur où s'affiche la progression."
      "5": "Le renderer crée le générateur du rendu à partir de la graine."
      "13": "Une image de la taille que la caméra a calculée."
      "14": "Un seul générateur pour tout le rendu, créé à partir de la graine. Il sera passé à chaque tirage."
      "16": "1.0 / samples, et pas 1 / samples : entre deux entiers, la division donnerait 0."
      "18": "Une ligne après l'autre, de haut en bas, dans l'ordre où le fichier s'écrit."
      "19": "La progression, sur la sortie d'erreur pour ne pas polluer l'image. Le retour chariot réécrit la même ligne."
      "22": "Chaque pixel repart d'une somme nulle."
      "23": "La nouvelle boucle : plusieurs rayons pour le même pixel."
      "24": "Un rayon vers un point au hasard dans la case. Le générateur avance à chaque appel."
      "25": "La couleur vient de l'intégrateur : le renderer ne sait pas comment elle se calcule. On additionne sans diviser, les double supportent des sommes bien au-dessus de 1."
      "27": "Une seule division par pixel, écrite comme une multiplication : la somme devient la moyenne."
      "30": "Les espaces effacent la fin du dernier message de progression, plus long."
      "31": "L'image est renvoyée directement : le compilateur la construit chez l'appelant, sans recopier les pixels."
    steps:
      - lines: "1-5"
        title: "Les outils"
        text: "La progression et le générateur. Plus rien sur le ciel ni sur les normales : c'est l'affaire de l'intégrateur."
      - lines: "9-16"
        title: "Préparer le rendu"
        text: "Une image vide, un générateur à partir de la graine, et le facteur qui transformera la somme en moyenne."
      - lines: "18-29"
        title: "Trois boucles"
        text: "Les lignes, les colonnes, puis les échantillons : pour chaque pixel, plusieurs rayons au hasard, une somme, une moyenne."
      - lines: "30-31"
        title: "Rendre l'image"
        text: "Un dernier message, et l'image part chez l'appelant."
  s05-main:
    notes:
      "2": "Pour std::make_shared, qui crée les sphères partagées par la liste."
      "6": "L'intégrateur des normales : main choisit comment colorer, le renderer ne fait qu'appeler."
      "8": "Le module de rendu : main lui délègue tout le parcours."
      "12": "La scène, une liste d'objets à toucher."
      "13": "La petite sphère, à une unité devant l'œil."
      "15": "Le sol : une sphère énorme, de rayon 100, dont on ne voit que le dessus."
      "18": "Une caméra aux réglages par défaut. Les accolades vides créent les réglages sans en changer un seul."
      "19": "Un intégrateur sans réglage : il n'a rien à configurer."
      "22": "100 échantillons pour le rendu final. Les 10 par défaut suffisent pour itérer."
      "25": "Tout le travail tient dans cet appel."
      "26": "L'écriture du fichier, à part : le renderer ne sait pas dans quel format l'image finira."
    steps:
      - lines: "1-9"
        title: "Les modules"
        text: "La caméra, la sphère, l'intégrateur, l'écriture PPM, le renderer et la scène."
      - lines: "12-16"
        title: "La scène"
        text: "Deux sphères dans une liste : la petite au centre, le sol en dessous."
      - lines: "18-22"
        title: "Les réglages"
        text: "Une caméra par défaut, l'intégrateur des normales, et des réglages de rendu où seul le nombre d'échantillons change."
      - lines: "24-27"
        title: "Rendre et écrire"
        text: "Un appel au renderer, un appel à l'écriture PPM. main ne fait plus que composer."
  s06-rng-h:
    notes:
      "3": "Nouveau : la racine carrée, pour normaliser le point tiré."
      "7": "Nouveau : la fonction renvoie un vecteur. math/ a le droit d'inclure math/."
      "26": "Une direction au hasard, uniforme sur toutes les directions de l'espace. Elle reçoit le générateur à modifier, et vit hors de la classe : c'est du hasard géométrique, pas l'état du générateur."
      "29": "En dessous de ce seuil, la racine carrée sort trop petite pour un double et la normalisation produirait des infinis."
      "30": "La méthode par rejet : on tire jusqu'à obtenir un point valable. En moyenne, deux essais suffisent."
      "31": "Un point au hasard dans le cube de -1 à 1. Les trois tirages sur trois lignes garantissent l'ordre x, y, z, donc la même image pour la même graine."
      "36": "La longueur au carré suffit pour savoir si on est dans la sphère, sans payer de racine."
      "38": "Seuls les points dans la sphère unité sont gardés. Ceux des coins du cube pencheraient les directions vers les diagonales."
      "39": "Dans la sphère, et pas collé au centre : les deux conditions pour un point utilisable."
      "40": "On ramène le point sur la sphère : même direction, longueur 1. La racine est calculée une seule fois."
    steps:
      - lines: "1-9"
        title: "Deux dépendances de plus"
        text: "La racine carrée et les vecteurs, pour la nouvelle fonction."
      - lines: "11-24"
        title: "La classe, inchangée"
        text: "Le générateur de la section 05 ne bouge pas."
      - lines: "26-29"
        title: "Une direction au hasard"
        text: "La fonction reçoit le générateur et fixe le seuil sous lequel un point est trop près du centre."
      - lines: "30-43"
        title: "Tirer, rejeter, normaliser"
        text: "Un point dans le cube, gardé seulement s'il est dans la sphère et pas au centre, puis ramené à une longueur de 1."
  s06-integrator-h:
    notes:
      "4": "Le générateur fait partie du contrat : le diffus en a besoin pour tirer ses rebonds."
      "6": "Comme NormalsIntegrator avant elle, l'interface interroge la liste d'objets."
      "10": "Une interface : une classe qu'on ne crée jamais seule, qu'on implémente."
      "12": "Destructeur virtuel : détruire un intégrateur à travers Integrator détruit bien l'objet entier."
      "13": "virtual : l'appel est résolu à l'exécution, selon l'intégrateur réellement reçu."
      "15": "Rng& sans const : tirer un nombre fait avancer le générateur. = 0 rend la méthode virtuelle pure : chaque intégrateur doit la fournir."
    steps:
      - lines: "1-6"
        title: "Les dépendances"
        text: "Rayon, générateur, couleur, scène : tout ce qui traverse le contrat."
      - lines: "10-16"
        title: "Une seule méthode"
        text: "radiance, et rien d'autre : la plus petite interface qui serve à la fois les normales et le diffus."
  s06-normals-h:
    notes:
      "3": "L'interface apporte déjà le rayon, la couleur, le générateur et la scène : une seule inclusion suffit."
      "7": "public Integrator : il signe le contrat. final : aucun intégrateur n'héritera de celui-ci."
      "11": "override : le compilateur vérifie que la signature est exactement celle de l'interface."
    steps:
      - lines: "3-3"
        title: "L'interface"
        text: "Une seule inclusion, celle du contrat."
      - lines: "7-12"
        title: "Le contrat"
        text: "La même méthode qu'avant, avec le générateur en plus et override en bout de ligne."
  s06-normals-cc:
    notes:
      "10": "Seule la signature change : le corps est celui de la section 05."
      "12": "Le générateur, reçu sans nom : le contrat l'impose, mais cet intégrateur n'a pas de hasard. Sans nom, pas d'avertissement de paramètre inutilisé."
      "20": "Toujours la normale en couleur, ou le ciel au-dessus."
    steps:
      - lines: "10-12"
        title: "La signature"
        text: "Le troisième paramètre arrive, sans nom."
      - lines: "13-21"
        title: "Le corps"
        text: "Inchangé : la normale ou le ciel."
  s06-path-h:
    notes:
      "7": "Le deuxième intégrateur, qui signe le même contrat."
      "9": "explicit : un entier ne se convertit pas en PathIntegrator par accident."
      "11": "Le contrat public, identique à celui des normales."
      "16": "trace est privée : la récursion est un détail de l'algorithme, le renderer n'en sait rien."
      "18": "La profondeur restante : combien de rebonds ce rayon a encore le droit de faire."
      "21": "La profondeur maximale, fixée à la construction : un réglage de l'algorithme de lumière, pas du parcours de l'image."
    steps:
      - lines: "7-13"
        title: "Le contrat public"
        text: "Un constructeur qui reçoit la profondeur, et radiance."
      - lines: "15-21"
        title: "Les détails privés"
        text: "La fonction récursive et la profondeur maximale, invisibles de l'extérieur."
  s06-path-cc:
    notes:
      "11": "La profondeur est rangée une fois pour toutes."
      "16": "radiance lance la récursion avec toute la profondeur permise."
      "22": "Le générateur, pour tirer la direction du rebond. Il est modifié à chaque tirage."
      "23": "Plus de rebond permis : le rayon est piégé dans un recoin, presque toute sa lumière est absorbée."
      "24": "Noir, la meilleure estimation. C'est ce qui assombrit les recoins et crée les ombres de contact."
      "32": "t commence à 0.001 et plus à 0 : un rebond qui part d'un point légèrement sous la surface ne doit pas la retoucher. C'est le remède à l'acné."
      "34": "Le rayon s'échappe : le ciel, seule source de lumière de la scène."
      "37": "La direction du rebond : la normale plus un vecteur unitaire au hasard. Les directions proches de la normale sortent plus souvent, comme le veut la loi de Lambert."
      "38": "Le rayon rebondi part du point d'impact."
      "39": "La récursion : la couleur vue ici est la moitié de ce que voit le rebond. 0.5 est un albédo gris, en attendant les matériaux. depth - 1 rapproche de l'arrêt."
    steps:
      - lines: "10-17"
        title: "Construire et lancer"
        text: "Le constructeur garde la profondeur, radiance démarre la récursion avec."
      - lines: "19-25"
        title: "L'arrêt"
        text: "Plus de rebond permis : noir."
      - lines: "27-35"
        title: "L'impact ou le ciel"
        text: "Un impact au-delà de 0.001, sinon le rayon voit le ciel."
      - lines: "37-39"
        title: "Le rebond"
        text: "Une direction lambertienne, puis la couleur du rebond atténuée de moitié."
  s06-renderer-h:
    notes:
      "7": "L'interface remplace le type concret : le renderer ne connaît plus aucun intégrateur précis."
      "12": "maxDepth n'est pas ici : il appartient au path tracer."
      "19": "N'importe quel intégrateur passe par cette référence. Ajouter un intégrateur ne touchera plus cette ligne."
    steps:
      - lines: "1-8"
        title: "Les dépendances"
        text: "integrator/integrator.h remplace integrator/normals.h."
      - lines: "12-20"
        title: "Le reste"
        text: "Les réglages et la fonction ne bougent pas, seul le type de l'intégrateur change."
  s06-render-call:
    notes:
      "2": "Le générateur avance d'abord pour choisir le point dans le pixel."
      "4": "Puis il part dans l'intégrateur, qui s'en sert pour ses rebonds. L'appel est virtuel : la bonne radiance est choisie à l'exécution."
  s06-main:
    notes:
      "2": "Le path tracer, avec 50 rebonds au plus. Remettre NormalsIntegrator ici suffit pour revoir les normales."
      "4": "Les réglages de rendu n'ont pas bougé : toujours les échantillons et la graine."
  s06-ppm-cc:
    notes:
      "3": "Pour std::clamp, qui borne la valeur avant de la transformer en octet."
      "4": "Pour la racine carrée, l'inverse du gamma 2."
      "8": "Ces deux aides n'existent que dans ce fichier : le reste du moteur ignore tout du gamma."
      "10": "La conversion de la lumière linéaire vers une valeur encodée pour l'écran."
      "11": "Une lumière nulle ou négative reste noire. La racine d'un nombre négatif donnerait NaN."
      "14": "Gamma 2 : l'écran mettra au carré, on prend la racine. 0.25 linéaire devient 0.5 dans le fichier."
      "17": "Le seul endroit où une couleur devient un octet. Elle arrive linéaire, elle repart encodée."
      "18": "Le gamma d'abord, sur la vraie valeur, avant de borner."
      "19": "0.999 et pas 1 : 256 × 1 donnerait 256, hors de l'octet. 256 × 0.999 donne 255."
      "20": "Multiplier par 256 et tronquer répartit [0, 1[ en 256 intervalles égaux, un par valeur d'octet."
    steps:
      - lines: "1-8"
        title: "Les outils"
        text: "Borner et prendre la racine, dans un espace privé au fichier."
      - lines: "10-15"
        title: "Linéaire vers gamma"
        text: "Une racine carrée, avec le noir protégé."
      - lines: "17-21"
        title: "Gamma vers octet"
        text: "Encoder, borner, puis répartir sur 256 valeurs."
  s06-image-test:
    notes:
      "1": "Le test PPM du jour 1, renommé : les canaux sont maintenant encodés en gamma, puis bornés."
      "3": "Trois cas en un pixel : trop clair, négatif, et 0.25, dont la racine vaut exactement 0.5."
      "8": "1.3 est borné à 255, -0.2 à 0, et 0.25 devient 0.5, soit 128. Sans gamma, ce dernier donnerait 64."
  s07-hittable-h:
    notes:
      "3": "Pour std::shared_ptr, dont HittablePtr est un alias."
      "4": "hit peut ne rien trouver : un optional vide."
      "6": "SurfaceHit et Shape : la géométrie de l'impact, telle que la forme la produit."
      "7": "scene est au-dessus de material dans le graphe : elle a le droit de l'inclure. Plus besoin de déclaration anticipée."
      "11": "L'impact vu par la scène : la géométrie, plus la matière."
      "12": "Le SurfaceHit est contenu tel quel, pas recopié champ par champ : point, normale, t et côté restent groupés."
      "13": "L'adresse du matériau touché. L'impact le désigne sans le posséder : aucun compteur à toucher, des millions de fois par rendu."
      "16": "Tout ce qu'un rayon peut toucher dans la scène : une primitive, une liste, demain une structure d'accélération."
      "18": "Destructeur virtuel : une Primitive détruite via un pointeur vers Hittable est détruite en entier."
      "19": "La même question que Shape::intersect, mais la réponse porte aussi le matériau."
      "21": "= 0 : chaque Hittable doit fournir sa réponse."
      "24": "Un nom court pour le type qu'on manipule partout : un objet de scène partagé, en lecture seule."
    steps:
      - lines: "1-9"
        title: "Les dépendances"
        text: "La géométrie de l'impact et le matériau. scene assemble les deux, elle est donc au-dessus des deux."
      - lines: "11-14"
        title: "L'impact complet"
        text: "Un SurfaceHit et l'adresse du matériau, côte à côte."
      - lines: "16-22"
        title: "Ce qui se laisse toucher"
        text: "Une seule méthode, hit, qui renvoie un HitRecord ou rien."
      - lines: "24-26"
        title: "L'alias"
        text: "HittablePtr, le pointeur partagé vers un Hittable constant, utilisé par la liste et par main."
  s07-primitive-h:
    notes:
      "5": "Primitive implémente Hittable, qui apporte au passage Shape et Material."
      "9": "Une primitive est un Hittable, et rien n'héritera d'elle."
      "11": "La forme arrive par valeur : la primitive en prend possession avec std::move, comme HittableList::add à la section 04."
      "12": "Même chose pour le matériau, partagé et en lecture seule : dix primitives peuvent recevoir le même matériau « sol »."
      "14": "La même question que tout Hittable : ce rayon me touche-t-il ?"
      "16": "override : le compilateur vérifie que c'est bien la méthode de Hittable qu'on remplace."
      "19": "La forme, qui sait répondre « où et avec quelle normale »."
      "20": "Le matériau, qui sait répondre « que devient le rayon ». La primitive possède les deux et ne calcule rien."
    steps:
      - lines: "1-7"
        title: "Ce dont elle a besoin"
        text: "Le pointeur partagé, et l'interface Hittable."
      - lines: "9-16"
        title: "Ce qu'elle promet"
        text: "Un constructeur qui prend une forme et un matériau, et la méthode hit de Hittable."
      - lines: "18-23"
        title: "Ce qu'elle garde"
        text: "La propriété partagée d'une forme et d'un matériau. Rien d'autre."
  s07-primitive-cc:
    notes:
      "1": "Le .cc inclut d'abord son propre header : s'il manque une inclusion au header, l'erreur apparaît ici."
      "3": "Pour std::invalid_argument, l'exception levée si un morceau manque."
      "4": "Pour std::move."
      "10": "Les deux pointeurs sont déplacés dans les membres : aucun compteur incrémenté pour rien."
      "11": "Une primitive sans forme ou sans matériau ferait planter le rendu loin d'ici. On refuse tout de suite."
      "12": "L'exception part au moment où la scène se construit, avec un message qui dit quoi corriger."
      "19": "Toute la géométrie est déléguée à la forme : la primitive ne sait pas si c'est une sphère."
      "21": "Rien touché : rien à habiller."
      "24": "Un HitRecord : l'impact de la forme, plus l'adresse du matériau. get() ne touche pas au compteur du pointeur partagé."
    steps:
      - lines: "1-6"
        title: "Les inclusions"
        text: "Le header, les exceptions standard et std::move."
      - lines: "8-15"
        title: "Le constructeur"
        text: "Prend possession de la forme et du matériau, et refuse un pointeur nul."
      - lines: "17-25"
        title: "hit"
        text: "Demande l'intersection à la forme, puis colle l'adresse du matériau sur la réponse."
  s07-hittable-list-h:
    notes:
      "6": "La liste ne connaît plus les formes : seulement des Hittable."
      "10": "La liste est elle-même un Hittable : l'intégrateur la touche comme un seul objet."
      "12": "Par valeur, puis déplacé : la liste prend possession de l'objet, comme à la section 04."
      "14": "Renvoie maintenant un HitRecord : l'impact le plus proche, avec son matériau."
      "16": "override : la signature doit être exactement celle de Hittable."
      "19": "Des primitives, d'autres listes, ce que l'on veut, tant que c'est un Hittable."
    steps:
      - lines: "1-8"
        title: "Les dépendances"
        text: "Le vecteur, le pointeur partagé et l'interface Hittable."
      - lines: "10-17"
        title: "Ce qu'elle promet"
        text: "Ajouter un objet, et répondre à hit comme n'importe quel Hittable."
      - lines: "18-22"
        title: "Ce qu'elle garde"
        text: "Un tableau de pointeurs partagés vers des Hittable constants."
  s07-hittable-list-cc:
    notes:
      "8": "std::move : le pointeur reçu par valeur est déplacé dans le tableau, sans copie."
      "14": "Vide au départ : tant que rien n'est touché, la liste n'a rien à renvoyer."
      "15": "La borne lointaine, qui va rétrécir à chaque impact trouvé."
      "17": "Par référence constante : sans le &, chaque tour copierait le pointeur et toucherait son compteur."
      "18": "On ne cherche que plus près que le meilleur impact connu."
      "20": "Un appel virtuel : l'objet peut être une primitive ou une autre liste, la boucle ne le sait pas."
      "22": "Plus proche que tout ce qu'on a vu : il prend la place."
      "23": "La distance se lit dans la partie géométrique de l'impact."
      "26": "L'impact le plus proche, matériau compris, ou rien."
    steps:
      - lines: "7-9"
        title: "add"
        text: "Range l'objet en prenant sa possession."
      - lines: "11-16"
        title: "Préparer la recherche"
        text: "Aucun impact, et une borne lointaine égale à celle demandée."
      - lines: "17-27"
        title: "Le plus proche gagne"
        text: "Chaque objet est interrogé sur un intervalle qui rétrécit. Le dernier impact trouvé est le plus proche."
  s07-vec3-h:
    notes:
      "1": "Répond à une question : ce vecteur est-il presque nul ? Le diffus en a besoin pour éviter une direction vide."
      "2": "Un cent-millionième. En dessous, une composante compte comme zéro."
      "3": "Valeur absolue : une composante à -1e-9 est aussi proche de zéro qu'une à +1e-9."
      "4": "Les trois composantes doivent être petites en même temps. Une seule suffit à donner une direction."
      "8": "Le miroir : v arrive, la fonction renvoie la direction de départ. n doit mesurer 1."
      "9": "Combien v avance le long de la normale. Négatif, puisque v arrive contre elle."
      "10": "On retire deux fois la part normale : une fois l'aplatit contre la surface, deux fois la renvoie de l'autre côté."
      "13": "Le verre : unitV doit mesurer 1, sinon cosTheta n'est plus un cosinus."
      "15": "Le seul réglage : le rapport des indices, η / η'. C'est l'appelant qui sait si le rayon entre ou sort."
      "16": "Le cosinus de l'angle d'arrivée. fmin le bloque à 1 : un arrondi à 1.0000000001 donnerait plus loin une racine de nombre négatif."
      "17": "La partie du rayon réfracté couchée le long de la surface."
      "18": "Elle vient du rayon incident, étirée par le rapport des indices : c'est là que le rayon se plie."
      "20": "Ce qu'il reste pour que le rayon réfracté mesure 1."
      "22": "fabs protège encore des arrondis : une valeur à -1e-17 donnerait NaN."
      "23": "La partie le long de la normale, vers l'intérieur de la surface, d'où le signe moins."
      "24": "Les deux parties recollées donnent le rayon qui traverse."
    steps:
      - lines: "1-6"
        title: "Presque nul"
        text: "Un vecteur dont les trois composantes sont minuscules n'a pas de direction exploitable."
      - lines: "8-11"
        title: "Le miroir"
        text: "Garder la part parallèle à la surface, retourner la part normale."
      - lines: "13-16"
        title: "Le verre : l'angle d'arrivée"
        text: "Un rayon unitaire, une normale, un rapport d'indices, et le cosinus de l'angle, protégé des arrondis."
      - lines: "17-25"
        title: "Le verre : deux morceaux"
        text: "La partie le long de la surface se plie selon le rapport, la partie normale complète pour faire une longueur de 1."
  s07-material-h:
    notes:
      "3": "Pour std::optional : un matériau peut ne rien renvoyer."
      "5": "SurfaceHit : le point touché, la normale et le côté. C'est tout ce que material connaît de la géométrie : ni la forme, ni la scène."
      "7": "Le générateur aléatoire : le diffus, le fuzz et Schlick tirent au sort."
      "12": "La réponse d'un matériau quand le rayon repart : un nouveau rayon et une atténuation, toujours ensemble."
      "13": "Le rayon qui repart, depuis le point touché."
      "14": "La part de lumière conservée, couleur par couleur. Elle multipliera ce que ramène le rayon suivant."
      "17": "L'interface : une seule question, posée à tous les matériaux."
      "19": "Destructeur virtuel : un Metal détruit via un pointeur vers Material est détruit en entier."
      "20": "La question : un rayon arrive ici, que devient-il ? Un Scatter s'il repart, rien s'il est absorbé."
      "21": "Le rayon qui arrive. Le métal et le verre en ont besoin, le diffus l'ignore."
      "22": "Un SurfaceHit, pas un HitRecord : le matériau n'a pas besoin de savoir qu'il est lui-même dans l'impact."
      "23": "Le générateur est passé par l'appelant, jamais global. = 0 : chaque matériau doit fournir sa réponse."
      "26": "Le diffus est un matériau, et le dernier de sa lignée."
      "28": "explicit : une couleur ne devient pas un Lambertian sans qu'on l'écrive."
      "29": "L'albédo : la couleur que la surface renvoie, rangée avant le corps vide du constructeur."
      "33": "override : le compilateur vérifie que la signature est exactement celle de Material."
      "36": "Seul réglage du diffus : sa couleur."
      "41": "Le constructeur du métal est dans le .cc : il doit plafonner le fuzz."
      "48": "La teinte du reflet. Un métal colore ce qu'il reflète : l'or rend tout doré."
      "49": "Le flou du reflet, de 0 (miroir parfait) à 1."
      "54": "Le verre ne prend qu'un nombre : son indice de réfraction. Il n'a pas de couleur."
      "62": "1.5 pour du verre, 1.33 pour de l'eau. Le rapport entrée ou sortie se calcule à chaque impact."
    steps:
      - lines: "1-10"
        title: "Les dépendances"
        text: "L'optional, SurfaceHit, le rayon, le générateur aléatoire et les vecteurs. Rien de scene/ : le matériau ne sait pas sur quoi il est posé."
      - lines: "12-15"
        title: "La réponse"
        text: "Scatter regroupe le rayon qui repart et ce que la surface garde de la lumière."
      - lines: "17-24"
        title: "La question"
        text: "Material ne fait qu'une chose : déclarer la règle de rebond que chaque matériau doit écrire."
      - lines: "26-37"
        title: "Le diffus"
        text: "Une couleur, et la règle de la section 06 déplacée ici."
      - lines: "39-50"
        title: "Le métal"
        text: "Une couleur et un flou. Le constructeur est dans le .cc parce qu'il corrige le flou."
      - lines: "52-65"
        title: "Le verre"
        text: "Un seul nombre, l'indice. Le reste se décide à chaque impact."
  s07-material-cc:
    notes:
      "1": "Le .cc inclut d'abord son propre header : s'il manque une inclusion au header, l'erreur apparaît ici."
      "3": "Pour std::pow et std::sqrt."
      "7": "Schlick n'est utile qu'ici : il reste privé à ce fichier."
      "9": "La part de lumière réfléchie par le verre, selon l'angle et le rapport des indices."
      "10": "Plus les deux milieux sont différents, plus ce rapport s'éloigne de 0."
      "11": "R0 : la réflexion de face. Environ 4 % pour du verre dans l'air."
      "12": "Vaut 0 de face et monte vers 1 en rasant : c'est ce terme qui fait du verre un miroir à l'horizon."
      "13": "On part de R0 et on monte vers 100 % à mesure que le regard rase la surface."
      "18": "Le diffus. Sa règle n'a pas changé depuis la section 06, elle a seulement quitté l'intégrateur."
      "19": "Paramètre sans nom : le diffus ignore le rayon entrant. Ne pas le nommer évite le warning « paramètre jamais utilisé »."
      "20": "Seulement la géométrie de l'impact : le diffus ne sait pas s'il habille une sphère ou, demain, un triangle."
      "22": "Normale plus vecteur unitaire aléatoire : la répartition de Lambert, plus de rebonds près de la normale."
      "23": "Le tirage peut tomber pile à l'opposé de la normale. La somme serait nulle, et donnerait des NaN au rebond suivant."
      "24": "Dans ce cas rare, on repart simplement le long de la normale."
      "27": "Les deux champs de Scatter, remplis dans l'ordre : le rayon, puis la couleur de la surface."
      "31": "Le métal range sa couleur et son flou."
      "32": "Au-delà de 1, la boule de flou engloberait des directions entièrement sous la surface. On plafonne."
      "40": "Le reflet parfait, symétrique par rapport à la normale."
      "42": "Un petit vecteur au hasard, dans une boule de rayon fuzz. À 0, il est nul : miroir parfait."
      "43": "On ramène le reflet à 1 avant de le décaler. Sinon le flou dépendrait de la longueur du rayon incident."
      "44": "Le rayon flou plonge sous la surface ou la longe : il ne peut pas repartir."
      "45": "Absorbé : un optional vide, pas de rayon, pas d'atténuation à lire."
      "48": "Le reflet repart, teinté par la couleur du métal."
      "55": "Par défaut, le rayon sort du verre : rapport η / 1."
      "56": "frontFace dit de quel côté il arrive. S'il entre, le rapport s'inverse : 1 / η. Inverser ces deux cas ne plante pas, le verre a juste l'air faux."
      "60": "refract et le calcul de l'angle exigent une direction de longueur 1."
      "62": "Le cosinus de l'angle d'arrivée, bloqué à 1 contre les arrondis."
      "64": "Le sinus se déduit du cosinus : sin² + cos² = 1."
      "66": "La loi demanderait un sinus de sortie plus grand que 1 : pas de solution."
      "67": "Ça n'arrive qu'en sortant du verre, avec un angle rasant : au-delà d'environ 42° pour η = 1.5."
      "68": "Si la réflexion totale s'impose, la décision est prise."
      "69": "Sinon seulement, on tire au sort : le nombre aléatoire n'est consommé que quand il sert."
      "71": "La part réfléchie selon Schlick : 4 % de face, presque tout en rasant."
      "72": "Monte-Carlo : un tirage sous la réflectance, le rayon réfléchit. Sur des dizaines d'échantillons, le mélange converge."
      "75": "Une seule direction sortira : réfléchie ou réfractée, jamais les deux."
      "77": "Le verre se comporte en miroir."
      "80": "Le rayon traverse et se plie selon le rapport des indices."
      "83": "Atténuation de 1 sur les trois couleurs : le verre n'absorbe rien."
    steps:
      - lines: "1-16"
        title: "Schlick, en privé"
        text: "La part de lumière que le verre réfléchit, de 4 % de face à presque tout en rasant. Personne d'autre n'en a besoin."
      - lines: "18-28"
        title: "Le diffus"
        text: "Normale plus vecteur aléatoire, avec une sortie de secours si la somme s'annule."
      - lines: "30-49"
        title: "Le métal"
        text: "Le constructeur plafonne le flou. scatter réfléchit, décale la pointe au hasard, et absorbe ce qui passe sous la surface."
      - lines: "51-64"
        title: "Le verre : d'où vient le rayon"
        text: "Le rapport des indices selon que le rayon entre ou sort, puis le cosinus et le sinus de l'angle d'arrivée."
      - lines: "66-73"
        title: "Le verre : réfléchir ou non"
        text: "Réflexion totale d'abord. Sinon, tirage au sort contre la réflectance de Schlick."
      - lines: "75-86"
        title: "Le verre : la direction"
        text: "Réflexion ou réfraction, et une atténuation neutre : le verre ne teinte rien."
  s07-integrator-h:
    notes:
      "6": "Avant : scene/hittable_list.h. L'intégrateur ne dépend plus d'un type concret, seulement de l'interface."
      "10": "L'interface de la section 06, inchangée sur le fond."
      "13": "Toujours une seule question : quelle lumière ramène ce rayon ?"
      "14": "Le seul mot qui change : n'importe quel Hittable. Une liste aujourd'hui, une structure d'accélération demain."
      "15": "Le générateur, toujours passé par l'appelant. = 0 : chaque intégrateur fournit sa réponse."
    steps:
      - lines: "1-8"
        title: "Les dépendances"
        text: "Le rayon, le générateur, les couleurs, et l'interface Hittable au lieu de la liste."
      - lines: "10-18"
        title: "L'interface"
        text: "radiance prend désormais un const Hittable&."
  s07-renderer-h:
    notes:
      "7": "Le renderer ne connaît que l'interface Integrator, jamais un intégrateur précis."
      "8": "Le monde est un Hittable : on inclut ce qu'on utilise, même si integrator.h l'apporte déjà."
      "12": "Les réglages du parcours, rien sur la lumière : la profondeur vit dans PathIntegrator depuis la section 06."
      "17": "La signature reste celle de la section 06, à un type près."
      "18": "N'importe quel Hittable. Le renderer le passe à l'intégrateur sans jamais l'ouvrir."
      "19": "L'intégrateur choisi par main : normales ou path tracing, le renderer ne fait pas la différence."
    steps:
      - lines: "1-10"
        title: "Les dépendances"
        text: "Caméra, image, intégrateur et monde : uniquement des types dont le renderer a besoin pour parcourir."
      - lines: "12-15"
        title: "Les réglages"
        text: "Échantillons par pixel et graine, inchangés."
      - lines: "17-22"
        title: "render"
        text: "Une caméra, un monde, un intégrateur, des réglages : une image."
  s07-normals-cc:
    notes:
      "11": "Comme l'interface : n'importe quel Hittable."
      "12": "Paramètre sans nom : les normales n'ont pas besoin du hasard."
      "15": "L'impact complet, matériau compris. Cet intégrateur ignore simplement le matériau."
      "16": "t commence à 0 : pas de rebond ici, donc pas d'acné à craindre."
      "18": "Rien touché : le ciel, comme partout."
      "20": "La normale vit maintenant dans la partie géométrique de l'impact."
      "21": "De [-1, 1] vers [0, 1] : chaque composante devient une couleur."
    steps:
      - lines: "1-8"
        title: "Les inclusions"
        text: "Le header, l'infini, l'optional et le ciel partagé."
      - lines: "10-19"
        title: "Toucher ou non"
        text: "Un seul rayon, sans rebond. Rien touché : le ciel."
      - lines: "20-24"
        title: "La normale en couleur"
        text: "Lue dans hit->surface, puis ramenée entre 0 et 1."
  s07-path-cc:
    notes:
      "1": "Le .cc inclut d'abord son propre header."
      "6": "Le ciel, partagé avec l'intégrateur des normales."
      "10": "La profondeur maximale est un réglage du path tracer, pas du renderer."
      "13": "L'entrée publique : la même pour tous les intégrateurs."
      "16": "Démarre la récursion avec toute la profondeur en réserve."
      "19": "La couleur ramenée par un rayon. La fonction s'appelle elle-même à chaque rebond."
      "21": "Le nombre de rebonds encore autorisés. Il descend de 1 à chaque appel."
      "22": "Le générateur passe de main en main jusqu'au matériau, jamais global."
      "23": "Trop de rebonds : on arrête. Sans cette limite, deux miroirs face à face feraient boucler la récursion."
      "24": "Un rayon qui n'a pas trouvé la lumière à temps ne rapporte rien : noir."
      "27": "On ne garde que les impacts à plus de 0.001 : un rayon qui repart ne doit pas retoucher la surface qu'il quitte, à cause des arrondis."
      "31": "Un HitRecord : la géométrie de l'impact, et le matériau touché."
      "33": "Rien touché : le rayon file vers le ciel."
      "34": "Le ciel est la seule source de lumière de la scène."
      "38": "Le seul endroit où géométrie et matière se rencontrent : le matériau de l'impact, appliqué à la surface de l'impact."
      "39": "Le matériau a absorbé le rayon."
      "40": "Absorbé : plus aucune lumière ne remonte par ce chemin."
      "43": "La lumière qu'apporte le rayon suivant, avec un rebond de moins en réserve."
      "44": "La surface filtre cette lumière, couleur par couleur : un sol rouge ne renvoie que du rouge."
    steps:
      - lines: "1-17"
        title: "L'entrée"
        text: "Le constructeur range la profondeur, radiance lance la récursion."
      - lines: "19-25"
        title: "La limite de profondeur"
        text: "Après trop de rebonds, le rayon ne rapporte plus rien."
      - lines: "27-35"
        title: "Le ciel"
        text: "Si le rayon ne touche rien, il ramène la couleur du ciel."
      - lines: "37-41"
        title: "Le matériau décide"
        text: "On demande au matériau touché ce que devient le rayon. Absorbé : noir."
      - lines: "42-47"
        title: "Le rebond"
        text: "On suit le rayon qui repart, et la surface filtre ce qu'il ramène."
  s07-material-test:
    notes:
      "1": "Le cœur de Catch2 : TEST_CASE, REQUIRE."
      "2": "Les comparateurs de nombres à virgule, dont WithinAbs."
      "4": "Pour std::sin et std::cos, qui placent un rayon à un angle précis."
      "7": "Le fichier testé : les trois matériaux, et par ricochet SurfaceHit et Rng."
      "8": "reflect et refract vivent dans vec3.h."
      "14": "Le tag [material] range ces quatre tests ensemble."
      "16": "Un rayon à 45° qui descend sur un sol horizontal."
      "17": "La part parallèle au sol est gardée : x reste à 1."
      "18": "La part normale est retournée : y passe de -1 à 1. Le rayon remonte."
      "24": "Un rayon qui tombe à la verticale sur du verre."
      "25": "Rapport 1 / 1.5 : le rayon entre dans le verre."
      "26": "Aucune part parallèle à la surface, donc rien à plier : x reste nul."
      "27": "Le rayon continue tout droit vers le bas."
      "31": "Un angle quelconque, 0.5 radian. Un angle remarquable laisserait passer des erreurs qui s'annulent."
      "33": "Un rayon unitaire qui descend avec cet angle, construit par son sinus et son cosinus."
      "34": "Le même passage de l'air au verre."
      "36": "Côté air : indice 1 fois le sinus de l'angle d'arrivée."
      "37": "Côté verre : indice 1.5 fois le sinus de l'angle de sortie. Snell-Descartes dit que les deux sont égaux."
      "43": "Un diffus gris. Sa couleur importe peu ici, on teste la direction."
      "44": "Un impact fabriqué à la main, sans sphère ni scène : un SurfaceHit suffit au matériau."
      "45": "À l'origine, sur un sol dont la normale monte."
      "47": "Un rayon qui tombe à la verticale. Le diffus l'ignore, mais la signature le demande."
      "49": "Une graine fixe : le test tire toujours les mêmes nombres et donne toujours le même résultat."
      "51": "Mille tirages. On ne teste pas un nombre au hasard, on teste une propriété qui doit tenir à chaque fois."
      "54": "Le diffus n'absorbe jamais : il renvoie toujours un rayon."
      "55": "Et ce rayon ne passe jamais sous la surface."
    steps:
      - lines: "1-11"
        title: "Ce dont le test a besoin"
        text: "Catch2, les fonctions trigonométriques et les matériaux."
      - lines: "13-19"
        title: "Le miroir"
        text: "Un rayon à 45° garde sa part parallèle et retourne sa part normale."
      - lines: "21-28"
        title: "Le verre de face"
        text: "Un rayon perpendiculaire traverse sans être dévié."
      - lines: "30-38"
        title: "Snell-Descartes"
        text: "Pour un angle quelconque, les deux côtés de la loi doivent être égaux."
      - lines: "40-58"
        title: "Le diffus reste au-dessus"
        text: "Mille rebonds sur un sol : tous repartent, aucun ne passe dessous."
  s07-scene-test:
    notes:
      "7": "Pour std::invalid_argument, l'exception attendue par le deuxième test."
      "9": "La forme qu'on habille. Le test de scène n'a pas besoin d'autre chose qu'une sphère."
      "10": "De vrais matériaux : le test vérifie qu'on récupère le bon, pas sa physique."
      "20": "Les impacts acceptés : devant le rayon, au-delà de 0.001, sans limite au loin."
      "21": "Un rayon qui part de l'origine et file vers les z négatifs, partagé par les trois tests."
      "24": "Fabrique une boule centrée sur l'axe du rayon, à la distance z, avec le matériau donné."
      "27": "Rayon 1 : la surface avant est à |z| - 1 de l'origine."
      "29": "La sphère et son matériau, réunis dans une primitive."
      "37": "Un matériau quelconque, dont on garde le pointeur pour comparer."
      "40": "Une boule à z = -5, touchée par le rayon."
      "43": "L'impact désigne exactement ce matériau-là : on compare les adresses."
      "44": "Et la géométrie vient bien de la sphère : la surface avant est à 4."
      "50": "Sans matériau, la construction échoue tout de suite, avec la bonne exception."
      "57": "Deux couleurs différentes : c'est le matériau qui dira quelle boule a gagné."
      "62": "Trois boules ajoutées dans le désordre : la plus proche n'est ni la première ni la dernière."
      "63": "La plus proche, à z = -4."
      "67": "La liste se touche comme un seul objet."
      "69": "Surface avant de la boule à -4 : t = 3."
      "70": "Et le matériau suit l'impact : c'est bien celui de la boule la plus proche."
    steps:
      - lines: "1-12"
        title: "Les inclusions"
        text: "Catch2, les exceptions, la sphère, les matériaux, la primitive et la liste."
      - lines: "14-32"
        title: "Les outils du test"
        text: "Un intervalle, un rayon commun, et une fabrique de boules habillées."
      - lines: "34-45"
        title: "Une primitive"
        text: "Elle renvoie l'impact de sa forme et l'adresse de son matériau."
      - lines: "47-52"
        title: "Un matériau obligatoire"
        text: "Un pointeur nul est refusé dès la construction."
      - lines: "54-71"
        title: "La liste"
        text: "Quel que soit l'ordre d'ajout, l'impact le plus proche gagne, avec son matériau."
  s07-main-cc:
    notes:
      "1": "Pour std::cout, où l'image est écrite."
      "2": "Pour std::make_shared et std::shared_ptr : chaque forme, chaque matériau et chaque primitive est partagé."
      "5": "La forme, sans matériau."
      "6": "Le path tracer, choisi ici et nulle part ailleurs."
      "12": "Ce qui réunit une forme et un matériau."
      "14": "Les fonctions d'aide de la scène restent privées à ce fichier."
      "16": "Un nom court pour un matériau partagé en lecture seule."
      "18": "Le helper du jour : une boule, c'est une sphère habillée d'un matériau."
      "22": "D'abord la forme pure : un centre et un rayon."
      "24": "Puis la primitive qui l'associe au matériau. L'équivalent de new Mesh(geometry, material)."
      "27": "Une couleur au hasard, chaque composante entre min et max."
      "30": "Une composante par ligne : l'ordre des tirages est garanti, donc la scène est la même sur tous les compilateurs."
      "36": "Choisit un matériau au hasard. choice est tiré par l'appelant, avant la position, pour garder l'ordre des tirages."
      "37": "80 % de diffus."
      "40": "Le produit de deux couleurs aléatoires tombe plus souvent sur des teintes sombres et saturées : la palette du livre."
      "41": "Le matériau neuf part directement dans un pointeur partagé, converti en MaterialPtr au retour."
      "43": "15 % de métal."
      "44": "Un métal clair, au moins 0.5 par couleur : un reflet trop sombre ne se verrait pas."
      "45": "Un flou modéré, jamais plus de 0.5."
      "48": "Les 5 % restants : du verre."
      "51": "Construit toute la scène et la renvoie."
      "53": "La scène a sa propre graine : changer celle du rendu ne déplace pas les sphères."
      "55": "Un sol gris. auto évite de répéter le type, déjà écrit à droite dans make_shared."
      "57": "Le sol est une sphère géante de rayon 1000, centrée 1000 sous l'origine : vue d'ici, elle est plate."
      "59": "Une grille de 22 × 22 cases autour de l'origine."
      "61": "Le type de matériau est tiré en premier, la position ensuite."
      "62": "Chaque petite sphère est décalée au hasard dans sa case, pour casser l'effet de grille."
      "64": "Rayon 0.2, posée sur le sol : son centre est à 0.2 de hauteur."
      "66": "La distance à la grosse sphère de métal, en (4, 1, 0)."
      "68": "Trop près, elle la chevaucherait."
      "69": "On saute cette case."
      "72": "Chaque petite sphère reçoit son propre matériau, tiré au sort."
      "76": "Les trois grosses sphères : verre, diffus brun, métal."
      "80": "Fuzz 0 : un miroir parfait."
      "81": "Le verre au centre, posé sur le sol avec son rayon de 1."
      "82": "Le diffus à gauche, le métal à droite."
      "90": "La scène est construite une fois, puis ne bouge plus."
      "92": "Les réglages de la caméra, rassemblés dans une structure : on ne change que ce qui s'écarte des valeurs par défaut."
      "94": "Un champ de vision serré, 20° : un téléobjectif qui resserre la scène."
      "95": "L'œil se place en hauteur, sur le côté."
      "96": "Il vise l'origine. La caméra en déduit ses axes par deux produits vectoriels."
      "97": "Tous les calculs de la caméra sont faits ici, une fois."
      "99": "Le path tracer, avec 50 rebonds au plus par rayon."
      "102": "50 rayons par pixel, moyennés : le bruit du diffus s'estompe."
      "105": "Le rendu tient en un appel : caméra, scène, intégrateur, réglages."
      "106": "La conversion en octets, et le gamma, n'ont lieu qu'ici."
    steps:
      - lines: "1-12"
        title: "Les inclusions"
        text: "main est tout en haut : il connaît les formes, les matériaux, la scène, la caméra, l'intégrateur, le rendu et la sortie."
      - lines: "14-25"
        title: "Habiller une sphère"
        text: "ball crée la forme, puis la primitive qui la relie à son matériau."
      - lines: "27-49"
        title: "Tirer au sort"
        text: "Une couleur au hasard, puis un matériau au hasard : 80 % de diffus, 15 % de métal, 5 % de verre."
      - lines: "51-57"
        title: "Le sol"
        text: "Un générateur à graine fixe, et une sphère géante qui fait office de plan."
      - lines: "59-74"
        title: "La grille de petites sphères"
        text: "Une sphère par case, décalée au hasard, sauf si elle chevauche la grosse sphère de métal."
      - lines: "76-85"
        title: "Les trois grosses"
        text: "Une de chaque matériau, côte à côte."
      - lines: "89-108"
        title: "Cadrer et rendre"
        text: "La caméra vise l'origine depuis (13, 2, 3), le path tracer suit 50 rebonds, le rendu moyenne 50 échantillons, l'image part sur la sortie standard."
  s07-release:
    notes:
      "1": "Un second dossier de build, en Release. Le dossier build/ reste en Debug pour le travail de tous les jours."
      "2": "Compile la version optimisée."
      "3": "Les tests tournent sur le build Debug : les erreurs y sont plus faciles à suivre."
      "4": "Lance le rendu optimisé, mesure son temps, et range l'image dans final.ppm."
closing: "Un matériau n'est qu'une règle qui dit où repart un rayon et combien de lumière il perd en route : tout le reste, c'est de la récursion et de la patience."
---

Jour 1, on avait un rayon par pixel et un ciel. Jour 2, il faut que ce rayon **touche** quelque chose. Ce billet suit les chapitres 5 à 11 de [*Ray Tracing in One Weekend*](https://raytracing.github.io/books/RayTracingInOneWeekend.html) de Peter Shirley, Trevor David Black et Steve Hollasch, dans l'architecture posée hier. Comme pour le jour 1, tout le code est là, fichier par fichier, et chaque étape compile.

Même principe qu'hier : le texte raconte les idées, le détail du code vit dans les blocs. Survole une ligne marquée d'un cercle pour savoir à quoi elle sert, un mot souligné pour sa définition, ou lance le **pas à pas** pour parcourir un fichier dans l'ordre.

Fil rouge de la journée : **chaque étape remplace une couleur inventée par une couleur calculée.** D'abord rouge si touché. Puis la normale en couleur. Puis la lumière qui rebondit. Puis la matière.

::devlog-section{num="01" kicker="ARCHITECTURE" title="Des dossiers qui répondent chacun à une question."}
::

Hier, le rayon partait de la caméra et ne rencontrait rien. Aujourd'hui, il rencontre des objets, ces objets ont une matière, et la lumière rebondit de l'un à l'autre. Ça fait beaucoup de questions différentes. La règle du jour 1 s'applique : une question, un dossier.

- `geometry/` répond à « est-ce que le rayon touche cette forme, où, et avec quelle normale ? ». La sphère, et la fiche qui décrit un impact. Rien d'autre : une forme n'a pas de couleur.
- `material/` répond à « une fois la surface touchée, où repart la lumière ? ». Le mat, le métal, le verre.
- `scene/` assemble : une forme **plus** un matériau, puis la liste de tout ce qui est posé dans la scène.
- `camera/` récupère la caméra, qui quitte `render/` quand elle prend des réglages (section 05).
- `integrator/` répond à « quelle couleur rapporte ce rayon ? ». C'est là que vivent les rebonds.
- `render/` ne garde que la boucle sur les pixels, qui quitte `main.cc` : `main` ne garde que la scène.
- `math/` gagne deux outils sans dépendance : un intervalle de distances valides, et un générateur aléatoire.

Voici l'arbre en fin de journée :

```
src/
├── main.cc                  la scène finale du livre
├── math/
│   ├── vec3.h               + nearZero, reflect, refract
│   ├── ray.h
│   ├── interval.h           NOUVEAU  un intervalle [min, max] de t
│   └── rng.h                NOUVEAU  générateur aléatoire explicite
├── image/
│   └── image.h / image.cc
├── io/
│   └── ppm.h / ppm.cc       + correction gamma
├── geometry/                NOUVEAU  les formes, sans matière
│   ├── shape.h              SurfaceHit + interface Shape
│   └── sphere.h / .cc
├── material/                NOUVEAU
│   └── material.h / .cc     Lambertian, Metal, Dielectric
├── scene/                   NOUVEAU  formes + matériaux
│   ├── hittable.h           HitRecord + interface Hittable
│   ├── primitive.h / .cc    une forme et son matériau
│   └── hittable_list.h/.cc  tous les objets de la scène
├── camera/                  NOUVEAU  quitte render/
│   └── camera.h / .cc       + réglages, échantillonnage, visée
├── integrator/              NOUVEAU
│   ├── integrator.h         interface Integrator
│   ├── sky.h                le dégradé du ciel
│   ├── normals.h / .cc      debug : la normale en couleur
│   └── path.h / .cc         les rebonds de la lumière
└── render/
    └── renderer.h / .cc     NOUVEAU  la boucle sur les pixels
tests/
├── vec3_test.cc
├── image_test.cc            gamma
├── camera_test.cc           nouvelle API
├── sphere_test.cc           NOUVEAU
├── scene_test.cc            NOUVEAU
└── material_test.cc         NOUVEAU
```

`main.cc` reste à la racine de `src/` : c'est le seul fichier qui n'appartient à aucun module, il les assemble tous.

### Le sens des flèches

Le jour 1 a posé la règle : les inclusions ne vont que dans un sens, du haut vers le bas. Avec les nouveaux dossiers, le graphe s'allonge mais reste une ligne droite :

```
main ──▶ render ──▶ integrator ──▶ scene ──▶ material ──▶ geometry ──▶ math
           │
           └──▶ camera, image
```

Chaque dossier ne connaît que ceux qui sont à sa droite. `geometry` ne sait pas qu'il existe des matériaux. `material` sait ce qu'est un impact, mais pas ce qu'est une sphère ni une scène. `render` parcourt les pixels sans savoir comment la lumière est calculée : c'est le travail de l'intégrateur. Une inclusion qui remonte ce graphe est un bug d'architecture, pas un détail.

### Pourquoi la géométrie ne connaît pas les matériaux

Il y a une façon plus directe d'écrire tout ça, et c'est celle du livre : la sphère porte son matériau. L'impact qu'elle renvoie dit donc **quel matériau** a été touché. Et c'est là que ça coince. La fiche d'impact doit connaître `Material` pour le désigner. Le matériau doit lire la fiche d'impact pour décider où repart le rayon. Deux headers qui ont besoin l'un de l'autre : si chacun inclut l'autre, ça ne compile plus, chacun attend que l'autre soit collé avant lui.

Le contournement classique, c'est la **déclaration anticipée** : écrire `class Material;` dans le header de la géométrie. Le compilateur apprend que le nom existe, assez pour garder une adresse, pas pour s'en servir. Ça compile. Mais le problème est seulement masqué : la géométrie continue de savoir que les matériaux existent, chaque forme doit en stocker un, et une forme ne peut pas en porter deux.

Ici, on supprime le problème au lieu de le contourner. Une forme ne répond qu'à « où, et avec quelle normale ? ». Elle renvoie une `SurfaceHit` : un point, une normale, une distance, un côté. Le matériau lit cette `SurfaceHit`, rien de plus. Et l'association « cette forme porte ce matériau » vit **au-dessus des deux**, dans `scene/` : une `Primitive`, c'est une forme et un matériau côte à côte. Toutes les flèches pointent vers le bas, le cycle a disparu, et il n'y a plus de déclaration anticipée nulle part.

Si tu viens de Three.js, tu connais déjà ce découpage : `new Mesh(geometry, material)`. La géométrie ne sait rien de la couleur, le matériau ne sait rien des sommets, et c'est le `Mesh` qui les marie. On y revient à la section 07.

### Une interface naît de son deuxième cas

Ce billet introduit trois interfaces : `Shape`, `Integrator` et `Hittable`. Aucune n'est écrite « au cas où ». La règle : on écrit d'abord le cas concret, et l'interface naît quand le **deuxième** cas arrive. `Integrator` naît à la section 06, quand le path tracing rejoint l'intégrateur des normales. `Hittable` naît à la section 07, quand la `Primitive` rejoint la liste.

`Shape` est l'exception, et autant le dire franchement : elle naît dès la section 04 avec un seul cas, la sphère. Le deuxième, le triangle, arrive au jour 3. On la pose tôt parce que c'est elle qui trace la frontière « une forme ne connaît pas les matériaux ». Sans elle, la sphère redeviendrait l'objet fourre-tout qu'on vient d'écarter.

Et plusieurs choses sont prévues, mais **pas** créées, parce qu'aucune n'a encore son deuxième cas :

- un `Film` qui accumulerait les échantillons avant de produire l'image : l'image suffit ;
- une `Scene` qui regrouperait le monde, le fond et plus tard les lumières : le monde suffit ;
- un `Background` : il n'y a qu'un ciel, le dégradé du jour 1 ;
- une interface `Camera` : il n'y a qu'un modèle de caméra ;
- un dossier `app/` pour la ligne de commande et les scènes prêtes à rendre : un seul `main.cc` suffit.

Chacun a sa place sur la carte, et chacun attendra la raison concrète de naître.

### CMake

Chaque nouveau `.cc` rejoint la bibliothèque `r3d_core`. Voici sa liste de fichiers en fin de journée, dans `CMakeLists.txt` :

```cmake [CMakeLists.txt] id=s01-core
add_library(r3d_core STATIC
  src/camera/camera.cc
  src/geometry/sphere.cc
  src/image/image.cc
  src/integrator/normals.cc
  src/integrator/path.cc
  src/io/ppm.cc
  src/material/material.cc
  src/render/renderer.cc
  src/scene/hittable_list.cc
  src/scene/primitive.cc
)
```

Et chaque nouveau test rejoint le programme de test, dans le même fichier :

```cmake [CMakeLists.txt] id=s01-tests
add_executable(r3d_tests
  tests/vec3_test.cc
  tests/image_test.cc
  tests/camera_test.cc
  tests/sphere_test.cc
  tests/scene_test.cc
  tests/material_test.cc
)
```

Ajoute-les au fur et à mesure : un fichier listé mais pas encore écrit fait échouer la configuration.

::devlog-section{num="02" kicker="LA SPHÈRE" title="Rayon contre sphère, une équation du second degré."}
::

Pourquoi une sphère d'abord ? Parce que c'est l'objet le plus simple à intersecter. Pas de sommets, pas de faces. Une sphère, c'est un centre et un rayon, rien d'autre.

### Le fil et la boule

Reprends le fil d'hier, tendu depuis l'œil à travers une case de la fenêtre. Pose une boule quelque part dehors. La seule question qui compte : **à quelle distance, le long du fil, la boule est-elle touchée ?**

Avance le long du fil, pas à pas. Ce nombre de pas, c'est $t$. Pour chaque valeur de $t$, on est à un point précis de l'espace. La question devient : pour quels $t$ ce point est-il sur la surface de la boule ?

Il n'y a que trois histoires possibles :

- le fil passe à côté : **aucun** point de contact ;
- le fil frôle la boule : **un** point, tangent ;
- le fil traverse la boule : **deux** points, l'entrée et la sortie.

Jamais trois. Une droite et une sphère ne se croisent pas plus de deux fois.

### Pourquoi le second degré

Une équation dont les solutions sont ces distances doit donc avoir zéro, une ou deux solutions. C'est exactement le comportement d'une équation du second degré, celle du lycée : $a t^2 + b t + c = 0$. Et ce n'est pas un hasard de forme : en écrivant « le point du fil est à distance $r$ du centre », le $t$ se retrouve multiplié par lui-même, et le carré apparaît tout seul.

Avant même de calculer les solutions, l'équation donne un nombre qui dit **combien** il y en a : le **discriminant**, $\Delta$. Négatif, aucune. Nul, une. Positif, deux.

Pour un raytracer, c'est la réponse oui ou non à « le rayon touche-t-il la sphère ? ». Un signe à tester, et on sait si ça vaut la peine de calculer la suite. La grande majorité des rayons ratent la sphère et s'arrêtent là.

::devlog-figure{n="01" caption="Le discriminant décide : zéro, une ou deux intersections. La normale part du point le plus proche"}
  :::demo-sphere-hit
  :::
::

### Pour mémoire, la formule

Un point $P$ est sur la surface si sa distance au centre $C$ vaut $r$. En vecteurs, sans racine carrée :

::devlog-formula{label="Surface de la sphère"}
$$
(P - C) \cdot (P - C) = r^2
$$
::

Le produit scalaire d'un vecteur avec lui-même, c'est sa longueur au carré. Si tu as déjà écrit `length(p - c) < r` dans un fragment shader pour dessiner un disque, c'est exactement ça, en 3D.

On remplace $P$ par le point du rayon, $P(t) = O + t\mathbf{D}$ :

::devlog-formula{label="Substitution"}
$$
(O + t\mathbf{D} - C) \cdot (O + t\mathbf{D} - C) = r^2
$$

On pose $\mathbf{oc} = C - O$ (du rayon vers le centre) :

$$
(t\mathbf{D} - \mathbf{oc}) \cdot (t\mathbf{D} - \mathbf{oc}) = r^2
$$

On développe, le produit scalaire est distributif :

$$
t^2 (\mathbf{D} \cdot \mathbf{D}) - 2t (\mathbf{D} \cdot \mathbf{oc}) + (\mathbf{oc} \cdot \mathbf{oc} - r^2) = 0
$$
::

Le second degré est là. Les trois coefficients sont de simples nombres, qu'on calcule avant de résoudre :

::devlog-formula{label="Coefficients"}
$$
a = \mathbf{D} \cdot \mathbf{D} \qquad b = -2 (\mathbf{D} \cdot \mathbf{oc}) \qquad c = \mathbf{oc} \cdot \mathbf{oc} - r^2
$$

$$
\Delta = b^2 - 4ac \qquad t = \frac{-b \pm \sqrt{\Delta}}{2a}
$$
::

Et le discriminant raconte la géométrie :

- **$\Delta < 0$** : pas de racine réelle. Le rayon passe à côté.
- **$\Delta = 0$** : une racine double. Le rayon frôle la sphère, tangent.
- **$\Delta > 0$** : deux racines. Le rayon entre en $t_1$ et ressort en $t_2$.

### La simplification h = b/2

$b$ contient un facteur $-2$. Pose $b = -2h$, donc $h = \mathbf{D} \cdot \mathbf{oc}$. La formule devient :

::devlog-formula{label="Forme réduite"}
$$
h = \mathbf{D} \cdot \mathbf{oc} \qquad \Delta' = h^2 - ac \qquad t = \frac{h \pm \sqrt{\Delta'}}{a}
$$
::

Même résultat, deux multiplications de moins, et une formule plus lisible. Le signe de $\Delta'$ est celui de $\Delta$ (on a juste divisé par 4) : la réponse oui ou non ne change pas.

Autre petit gain possible : si $\mathbf{D}$ est normalisé, $a = 1$ et la division disparaît. On ne l'impose pas. Un rayon avec une direction non normalisée reste valide, et ne pas normaliser évite une racine carrée par rayon.

### Garder le bon t

Deux racines, mais une seule nous intéresse : **la plus petite positive**.

La plus petite, parce que c'est la face qu'on voit en premier : le fil touche l'entrée avant la sortie. Positive, parce qu'un $t$ négatif est *derrière* l'origine du rayon, dans le dos de l'œil.

Fais le test dans la démo : place O derrière la sphère et vise à l'opposé. Les deux racines existent mathématiquement, mais elles sont toutes les deux négatives. Ça ne doit rien afficher.

Cas particulier : O dans la sphère. Alors $c < 0$, $t_1 < 0 < t_2$, et c'est $t_2$ qu'on garde. La première version ci-dessous l'ignore, la vraie classe `Sphere` de la section 04 le gère. Ça deviendra crucial pour le verre.

### Premier rendu : un disque rouge

On commence dans `main.cc`, en jetable. La fonction d'intersection renvoie soit une distance, soit rien. C'est plus honnête qu'un nombre avec une valeur magique `-1.0` pour « raté » : impossible d'oublier le cas raté, le type l'impose.

Voici `src/main.cc` à cette étape : une sphère, un test d'impact, du rouge ou du ciel.

```cpp [src/main.cc] id=s02-main
#include <cmath>
#include <iostream>
#include <optional>

#include "image/image.h"
#include "io/ppm.h"
#include "math/ray.h"
#include "math/vec3.h"
#include "render/camera.h"

namespace {

std::optional<double> hitSphere(const r3d::Point3& center,
                                double radius,
                                const r3d::Ray& ray) {
    const r3d::Vec3 oc = center - ray.origin();
    const double a = ray.direction().lengthSquared();
    const double h = r3d::dot(ray.direction(), oc);
    const double c = oc.lengthSquared() - radius * radius;

    const double discriminant = h * h - a * c;
    if (discriminant < 0.0) {
        return std::nullopt;
    }
    const double t = (h - std::sqrt(discriminant)) / a;
    if (t <= 0.0) {
        return std::nullopt;
    }
    return t;
}

r3d::Color skyColor(const r3d::Ray& ray) {
    const r3d::Vec3 direction =
        r3d::unitVector(ray.direction());
    const double a = 0.5 * (direction.y + 1.0);
    const r3d::Color white{1.0, 1.0, 1.0};
    const r3d::Color blue{0.5, 0.7, 1.0};
    return (1.0 - a) * white + a * blue;
}

r3d::Color rayColor(const r3d::Ray& ray) {
    const std::optional<double> t =
        hitSphere(r3d::Point3{0, 0, -1}, 0.5, ray);
    if (t.has_value()) {
        return r3d::Color{1, 0, 0};
    }
    return skyColor(ray);
}

}  // namespace

int main() {
    const r3d::Camera camera(400, 16.0 / 9.0);
    r3d::Image image(camera.imageWidth(),
                     camera.imageHeight());

    for (int j = 0; j < image.height(); ++j) {
        for (int i = 0; i < image.width(); ++i) {
            const r3d::Ray ray = camera.rayForPixel(i, j);
            image.setPixel(i, j, rayColor(ray));
        }
    }

    r3d::writePpm(std::cout, image);
    return 0;
}
```

Le ciel du jour 1 devient une fonction à part, `skyColor` : `rayColor` se lit maintenant comme la phrase « si on touche la sphère, rouge, sinon le ciel ». Un disque rouge plat, au centre, sur le ciel. Pas impressionnant, mais c'est la preuve que la chaîne caméra → rayon → intersection fonctionne.

::devlog-note{kicker="PIÈGE"}
Le livre commence par une version qui renvoie un simple booléen. Elle ignore le signe de t. Résultat : une sphère placée derrière la caméra apparaît quand même à l'écran. C'est le premier bug qu'on attrape quand on déplace la caméra. Le `if (t <= 0.0)` ci-dessus est là pour ça.
::

::devlog-section{num="03" kicker="LES NORMALES" title="Une flèche perpendiculaire à la surface."}
::

Pour éclairer une surface, il faut savoir **dans quelle direction elle regarde**. Une lampe au-dessus d'une table éclaire le plateau, pas le dessous.

### Une épingle plantée dans la boule

Plante une épingle dans la boule, bien droite, ni penchée à gauche ni à droite. Elle est perpendiculaire à la surface à cet endroit. Cette épingle, c'est la **normale** : une flèche qui dit de quel côté la surface fait face.

Toute l'optique de la suite part de là. La lumière diffuse dépend de l'angle entre la normale et la lumière. Un reflet est symétrique par rapport à la normale. La réfraction se plie autour d'elle.

Sur une sphère, la normale est gratuite. L'épingle bien droite pointe exactement dans l'axe du centre vers le point touché. La flèche $P - C$ est déjà la bonne direction.

### Pourquoi une longueur de 1

Seule la direction de la normale compte, pas sa longueur. Or tous les calculs qui vont s'en servir sont des produits scalaires, et un produit scalaire mélange direction **et** longueur. Avec une flèche de longueur 2, l'éclairage serait deux fois trop fort. On ramène donc la normale à une longueur de 1 : elle est **normalisée**, ou unitaire, et le produit scalaire ne mesure plus que l'angle.

Sur une sphère, la flèche du centre vers la surface mesure exactement $r$. Diviser par $r$ suffit :

::devlog-formula{label="Normale sortante"}
$$
\mathbf{n} = \frac{P - C}{r}
$$
::

Diviser par $r$ au lieu d'appeler `unitVector()` économise une racine carrée. Mais ça suppose que $P$ est exactement sur la sphère. En flottant, il l'est à $10^{-7}$ près, ce qui suffit.

### Voir les normales

Le réflexe shader s'applique tel quel : une normale a des composantes dans $[-1, 1]$, une couleur dans $[0, 1]$. On remappe :

::devlog-formula{label="Normale vers couleur"}
$$
\text{couleur} = \tfrac{1}{2} (\mathbf{n} + 1)
$$
::

Seule la fonction `rayColor` de `src/main.cc` change : au lieu du rouge, elle calcule le point touché, sa normale, et la convertit en couleur.

```cpp [src/main.cc] id=s03-raycolor
r3d::Color rayColor(const r3d::Ray& ray) {
    const r3d::Point3 center{0, 0, -1};
    const std::optional<double> t =
        hitSphere(center, 0.5, ray);
    if (t.has_value()) {
        const r3d::Point3 hitPoint = ray.at(t.value());
        const r3d::Vec3 normal = (hitPoint - center) / 0.5;
        return 0.5 * (normal + r3d::Color{1, 1, 1});
    }
    return skyColor(ray);
}
```

La sphère devient un dégradé bleu-vert-rose : rouge vers +x, vert vers le haut, bleu vers la caméra. C'est **l'outil de debug le plus utile de la journée**. Si une normale est fausse, ça se voit tout de suite : faces inversées, taches, discontinuités.

::devlog-your-render{src="/renders/r3d/jour-2-normales.png" alt="Une sphère colorée par ses normales sur un ciel dégradé" caption="Rendu de référence · normales en couleur, un rayon par pixel"}
::

::devlog-note{kicker="PIÈGE"}
Une normale non normalisée ne casse pas l'image en vue normales : elle la sature. Le jour où tu branches l'éclairage, tout devient trop clair ou trop sombre selon la taille de la sphère. Règle : une normale sort de la géométrie déjà unitaire, toujours.
::

### Dedans ou dehors

L'épingle plantée de l'extérieur pointe vers l'extérieur. Mais un rayon peut toucher la surface **depuis l'intérieur**. Pense à une bille de verre : le rayon entre par la face avant, traverse, puis touche la face arrière de l'intérieur pour ressortir. À ce moment-là, l'épingle pointe dans la même direction que lui, vers le dehors, au lieu de lui faire face.

Il faut donc savoir de quel côté on arrive. Deux conventions possibles :

1. La normale pointe toujours dehors. Le matériau calcule lui-même de quel côté vient le rayon.
2. La normale pointe toujours **contre le rayon**. On retient à part de quel côté on était : face avant (`frontFace`) ou face arrière.

Le livre choisit la 2, et c'est ce qu'on fait.

Le test reprend le produit scalaire, celui qui dit si deux flèches regardent du même côté. Si le rayon et la normale sortante se tournent le dos, le rayon arrive de l'extérieur : face avant. S'ils regardent du même côté, il vient de l'intérieur : face arrière, et on retourne l'épingle.

Pour mémoire :

::devlog-formula{label="frontFace"}
$$
\text{frontFace} = \mathbf{D} \cdot \mathbf{n}_{\text{sortante}} < 0
$$

$$
\mathbf{n} = \begin{cases} \mathbf{n}_{\text{sortante}} & \text{si frontFace} \\ -\mathbf{n}_{\text{sortante}} & \text{sinon} \end{cases}
$$
::

Le compromis : la géométrie fait un peu de travail en plus à chaque impact, mais les matériaux n'ont plus à se poser la question. Comme on aura une seule forme de géométrie aujourd'hui et trois matériaux, c'est le bon côté pour payer. Ce calcul vivra dans `SurfaceHit::setFaceNormal`, juste en dessous.


::devlog-section{num="04" kicker="PLUSIEURS OBJETS" title="Une interface, une liste, le plus proche gagne."}
::

Une sphère ne fait pas une scène. Dès qu'il y en a deux, `rayColor` ne peut plus appeler `hitSphere` en dur. Il lui faut une question plus générale : « ce rayon touche-t-il *quelque chose* ? », sans savoir ce qu'est ce quelque chose.

Trois pièces répondent à cette question. Un contrat que toute forme signe. Une liste qui interroge chaque forme. Et une plage de distances qui se resserre à chaque réponse.

### Une plage de distances

Commençons par la plus petite. Le long d'un rayon, tous les impacts ne comptent pas. Un impact derrière la caméra ne se voit pas. Un impact plus loin que l'objet le plus proche déjà trouvé est caché. Seuls comptent les $t$ compris entre deux bornes, $t_{\min}$ et $t_{\max}$.

On pourrait passer ces deux bornes comme deux nombres côte à côte. C'est une inversion qui attend son heure : rien n'empêche d'écrire le max à la place du min. On les range donc ensemble, dans un intervalle.

Le fichier `src/math/interval.h` ne contient que ça : deux bornes, et deux façons de demander si un nombre est dedans.

```cpp [src/math/interval.h] id=s04-interval-h
#pragma once

namespace r3d {

struct Interval {
    double min;
    double max;

    bool contains(double x) const {
        return min <= x && x <= max;
    }
    bool surrounds(double x) const {
        return min < x && x < max;
    }
};

}  // namespace r3d
```

La différence entre les deux questions tient aux bornes. `contains` les accepte, `surrounds` les rejette : un impact pile à $t_{\min}$ ne compte pas. C'est ce qu'on veut pour la sphère, et la fin de la section dira pourquoi.

### Un contrat : « sais-tu dire si ce rayon te touche ? »

Imagine la scène comme une salle remplie de formes de toutes sortes : des sphères aujourd'hui, des triangles demain. Le rayon traverse la salle et pose à chacune la même question. Il ne veut pas savoir à qui il parle. Il veut seulement que chacune sache répondre.

C'est exactement ce qu'est une **interface** : une liste de questions auxquelles un objet s'engage à répondre, sans dire comment. La nôtre s'appelle `Shape`, « forme », et elle ne contient qu'une question : `intersect`. Donne-moi un rayon et une plage de distances, je te dis si tu me croises, où, et avec quelle normale. Rien sur la couleur ni la matière : la section 01 l'a dit, une forme n'en sait rien.

Le compilateur C++ ne se contente pas d'une promesse orale. Il doit **savoir**, avant même que le programme tourne, que chaque forme sait répondre à `intersect`. L'interface est ce papier signé. Une classe qui la déclare sans fournir `intersect` ne compile pas.

Reste un mystère : quand le rayon demande `intersect` à une forme dont il ne connaît que l'interface, quel code s'exécute ? Celui de la sphère, si c'est une sphère. Celui du triangle, si c'est un triangle. Le choix se fait à l'exécution, selon ce qu'est vraiment l'objet. C'est le **polymorphisme** : une même question, plusieurs façons d'y répondre, et c'est l'objet qui choisit la sienne. En C++, une méthode qui se comporte ainsi est dite **virtuelle**.

Si tu as manipulé Three.js, tu connais l'idée : un `Mesh` accepte une `SphereGeometry` comme une `BoxGeometry`, sans savoir laquelle il tient. Elles partagent un ancêtre commun, `BufferGeometry`, et chacune remplit ses sommets à sa manière.

Une seule forme existe aujourd'hui, et la section 01 a annoncé la règle : une interface naît de son deuxième cas. `Shape` est l'exception assumée. Le triangle du jour 3 est son deuxième cas, et la poser dès maintenant fixe la frontière entre la géométrie et le reste.

### La fiche de l'impact

Quand une forme répond « oui, tu me touches », elle doit dire où et comment. Ces réponses tiennent sur une fiche, la `SurfaceHit`, que remplit la forme touchée et que lira la suite du rendu :

- le **point** d'impact dans l'espace ;
- la **normale** à cet endroit, déjà orientée contre le rayon ;
- la **distance** $t$ le long du rayon ;
- **frontFace** : le rayon arrive-t-il de dehors ou de dedans ?

C'est sur cette fiche que vit `setFaceNormal`, le calcul de la section précédente. La forme touchée lui donne sa normale sortante, la fiche décide de quel côté vient le rayon et retourne la normale si besoin. Et c'est tout : la fiche décrit la **surface**, d'où son nom. Le matériau ne sera jamais ajouté dedans. À la section 07, une autre fiche, côté `scene/`, portera la `SurfaceHit` **et** le matériau.

Et quand rien n'est touché ? La question renvoie une fiche **ou rien**. Le livre fait autrement : la fonction répond vrai ou faux, et remplit une fiche passée en paramètre, réutilisée pendant toute la boucle. Ça marche, mais entre deux appels la fiche traîne à moitié remplie. Ici, soit on reçoit une fiche complète, soit on ne reçoit rien : pas d'état intermédiaire. Le coût est nul en pratique. La fiche fait une soixantaine d'octets, et le compilateur la construit directement à l'endroit où l'appelant la range (RVO), sans copie.

Le fichier `src/geometry/shape.h` pose ces deux pièces côte à côte : la fiche, puis le contrat.

```cpp [src/geometry/shape.h] id=s04-shape-h
#pragma once

#include <optional>

#include "math/interval.h"
#include "math/ray.h"
#include "math/vec3.h"

namespace r3d {

struct SurfaceHit {
    Point3 point;
    Vec3 normal;
    double t = 0.0;
    bool frontFace = false;

    void setFaceNormal(const Ray& ray,
                       const Vec3& outwardNormal) {
        frontFace = dot(ray.direction(), outwardNormal) < 0.0;
        if (frontFace) {
            normal = outwardNormal;
        } else {
            normal = -outwardNormal;
        }
    }
};

class Shape {
public:
    virtual ~Shape() = default;
    virtual std::optional<SurfaceHit> intersect(
            const Ray& ray,
            Interval rayT) const = 0;
};

}  // namespace r3d
```

Une dernière ligne mérite qu'on s'y arrête : le destructeur virtuel. Un objet C++ a un moment où il disparaît, et c'est là qu'il rend ce qu'il possède. L'`Image` du jour 1 libère ses pixels de cette façon. Ce principe s'appelle RAII, et c'est pour ça que R3D n'écrit jamais `new` ni `delete` : chaque objet sait faire son propre ménage. Quand on détruit une sphère qu'on ne connaît que comme une `Shape`, ce ménage doit lui aussi passer par la vraie nature de l'objet. Sans `virtual`, seule la partie `Shape` serait nettoyée, et la partie sphère serait oubliée.

### La sphère signe le contrat

La sphère de la section 02 était une fonction isolée. Elle devient un objet qui déclare : « je suis une `Shape` ». Deux mots-clés verrouillent cette déclaration. `override` sur `intersect` dit « ceci est ma réponse à la question du contrat » : si la signature ne correspond pas exactement, la compilation échoue au lieu de créer en silence une méthode de plus. `final` sur la classe dit que personne ne dérivera de la sphère : personne n'en a besoin. On met `override` partout.

Le header `src/geometry/sphere.h` annonce une sphère : un centre, un rayon, et sa réponse à `intersect`. Pas de matériau, et il n'y en aura jamais.

```cpp [src/geometry/sphere.h] id=s04-sphere-h
#pragma once

#include "geometry/shape.h"

namespace r3d {

class Sphere final : public Shape {
public:
    Sphere(const Point3& center, double radius);

    std::optional<SurfaceHit> intersect(
            const Ray& ray,
            Interval rayT) const override;

private:
    Point3 center_;
    double radius_;
};

}  // namespace r3d
```

Le calcul lui-même vit dans `src/geometry/sphere.cc`.

```cpp [src/geometry/sphere.cc] id=s04-sphere-cc
#include "geometry/sphere.h"

#include <cmath>

namespace r3d {

Sphere::Sphere(const Point3& center, double radius)
    : center_(center), radius_(radius) {
    if (radius_ < 0.0) {
        radius_ = 0.0;
    }
}

std::optional<SurfaceHit> Sphere::intersect(
        const Ray& ray,
        Interval rayT) const {
    const Vec3 oc = center_ - ray.origin();
    const double a = ray.direction().lengthSquared();
    const double h = dot(ray.direction(), oc);
    const double c = oc.lengthSquared() - radius_ * radius_;

    const double discriminant = h * h - a * c;
    if (discriminant < 0.0) {
        return std::nullopt;
    }

    const double sqrtDiscriminant = std::sqrt(discriminant);
    const double nearRoot = (h - sqrtDiscriminant) / a;
    const double farRoot = (h + sqrtDiscriminant) / a;

    double root = nearRoot;
    if (!rayT.surrounds(nearRoot)) {
        if (!rayT.surrounds(farRoot)) {
            return std::nullopt;
        }
        root = farRoot;
    }

    SurfaceHit hit;
    hit.t = root;
    hit.point = ray.at(root);
    const Vec3 outwardNormal =
        (hit.point - center_) / radius_;
    hit.setFaceNormal(ray, outwardNormal);
    return hit;
}

}  // namespace r3d
```

C'est `hitSphere` de la section 02, plus deux choses. D'abord la racine lointaine : si la racine proche est hors de la plage, on essaie l'autre. C'est le cas où l'origine du rayon est dans la sphère. Ensuite, une fiche complète, avec sa normale orientée. Le constructeur ramène un rayon négatif à 0 : on y revient à la fin de la section 07.

Retiens bien ces deux fichiers : ils ne bougeront plus de la journée. Ni les rebonds ni les matériaux n'auront besoin d'y toucher.

### Une liste, et la question de la propriété

La scène est une liste de formes. Elle vit dans `scene/`, pas dans `geometry/` : une liste n'est pas une forme, c'est ce qui **assemble** les formes. Pour l'instant, c'est une classe concrète, sans interface : `rayColor` la connaît telle quelle. Quand la section 07 lui donnera un deuxième cas, la `Primitive`, l'interface `Hittable` naîtra et la liste la signera.

Une liste de quoi, exactement ? Pas de `Shape` directement. Une sphère et un futur triangle n'ont pas les mêmes champs, donc pas la même taille. Une rangée de cases toutes identiques ne peut pas les contenir. On range donc dans la liste non pas les formes, mais leur **adresse** : un pointeur, qui a toujours la même taille, quel que soit l'objet au bout.

Un pointeur pose aussitôt une question : *qui libère l'objet, et quand ?* Si la liste disparaît, faut-il détruire les sphères ? Et si quelqu'un d'autre s'en sert encore ? C'est la question de la **propriété**.

Le C++ y répond avec des **pointeurs intelligents** : des pointeurs qui savent quand libérer ce qu'ils désignent. Il y en a deux familles.

- `std::unique_ptr` : un seul propriétaire. Quand il disparaît, l'objet disparaît avec lui. Léger, mais impossible à partager.
- `std::shared_ptr` : plusieurs propriétaires. Chaque copie du pointeur incrémente un compteur, chaque destruction le décrémente. L'objet meurt quand le compteur tombe à zéro, c'est-à-dire quand plus personne ne le désigne.

On prend le partagé, parce qu'une même forme sera bientôt désignée à plusieurs endroits : par la `Primitive` qui l'associe à un matériau (section 07), et au jour 3 par l'arbre d'accélération en plus de la liste. Le prix : un compteur atomique, pour rester juste si plusieurs threads copient le pointeur en même temps, et un détour par l'adresse à chaque appel.

Le type exact est `std::shared_ptr<const Shape>`. Le `const` est dans le pointeur : la liste peut lire la forme et lui poser la question `intersect`, qui est elle-même `const`, mais jamais la modifier. Une forme construite ne bouge plus. C'est ce qui rendra le partage sans danger quand plusieurs threads liront la même scène au jour 3.

Reste la façon dont `add` reçoit le pointeur : **par valeur**, puis `std::move` vers la rangée. Passer par valeur, c'est annoncer « je prends possession ». Le paramètre est la copie de l'appelant, que `add` a le droit de vider. `std::move` ne déplace rien par lui-même : il dit « je n'ai plus besoin de cette variable, son contenu peut être transféré ». La rangée récupère alors l'adresse et le compteur tels quels, sans les copier. Dans le cas courant, `world.add(std::make_shared<Sphere>(...))`, le pointeur est un temporaire : il est transféré dans le paramètre, puis dans la rangée, et le compteur ne bouge pas une seule fois. Avec une référence constante, `push_back` devrait copier, donc incrémenter le compteur, même pour un temporaire. La différence est minime ici, on n'ajoute des formes qu'à la construction de la scène. Ce qui compte, c'est que la signature dise ce que fait la fonction.

Le header `src/scene/hittable_list.h` déclare cette liste : une rangée de pointeurs partagés, un moyen d'en ajouter, et la question posée à toute la scène.

```cpp [src/scene/hittable_list.h] id=s04-hittable-list-h
#pragma once

#include <memory>
#include <vector>

#include "geometry/shape.h"

namespace r3d {

class HittableList {
public:
    void add(std::shared_ptr<const Shape> shape);

    std::optional<SurfaceHit> hit(const Ray& ray,
                                  Interval rayT) const;

private:
    std::vector<std::shared_ptr<const Shape>> shapes_;
};

}  // namespace r3d
```

### Le plus proche gagne

La liste interroge chaque forme, mais un rayon peut en traverser plusieurs. On veut la **première** touchée, celle qu'on voit.

L'idée la plus simple serait de collecter tous les impacts, puis de garder le plus petit $t$. Il y a mieux : l'intervalle $[t_{\min}, t_{\max}]$ **rétrécit** à chaque impact. Après avoir touché A en $t = 4$, plus besoin de chercher au-delà de 4. B, derrière, est rejeté par sa propre sphère, sans qu'on ait à comparer quoi que ce soit.

Pour mémoire, l'algorithme :

::devlog-formula{label="Closest hit"}
$$
t_{\text{proche}} \leftarrow t_{\max}
$$

$$
\forall\ \text{objet} : \quad \text{si l'objet est touché dans } \left]t_{\min},\ t_{\text{proche}}\right[ \text{ en } t, \text{ alors } t_{\text{proche}} \leftarrow t
$$
::

::devlog-figure{n="02" caption="Ordre A, B, C. Chaque hit raccourcit l'intervalle : C est rejetée sans changer le résultat"}
  :::schema-closest-hit
  :::
::

L'ordre de la liste n'a rien à voir avec la distance. A, testée en premier, ramène l'intervalle à $[0.001,\ 7.53]$. B, plus proche, est encore dedans et le réduit à $2.96$. Les deux racines de C tombent au-delà : rejetée. Le résultat ne dépend pas de l'ordre, seul le nombre de tests inutiles en dépend.

C'est le même résultat que le `Raycaster` de Three.js, qui teste tous les objets puis trie les impacts par distance. Mais ici on ne trie rien et on ne garde qu'une fiche : on n'a besoin que du premier.

Le fichier `src/scene/hittable_list.cc` fait exactement ce que dit la formule.

```cpp [src/scene/hittable_list.cc] id=s04-hittable-list-cc
#include "scene/hittable_list.h"

#include <utility>

namespace r3d {

void HittableList::add(std::shared_ptr<const Shape> shape) {
    shapes_.push_back(std::move(shape));
}

std::optional<SurfaceHit> HittableList::hit(
        const Ray& ray,
        Interval rayT) const {
    std::optional<SurfaceHit> closestHit;
    double closestT = rayT.max;

    for (const std::shared_ptr<const Shape>& shape : shapes_) {
        const Interval searchRange{rayT.min, closestT};
        const std::optional<SurfaceHit> hit =
            shape->intersect(ray, searchRange);
        if (hit.has_value()) {
            closestHit = hit;
            closestT = hit->t;
        }
    }
    return closestHit;
}

}  // namespace r3d
```

La distance du plus proche, `closestT`, démarre à $t_{\max}$ et ne fait que diminuer. La fiche du plus proche démarre vide, et se remplit au premier impact.

### Brancher la liste

Dans `main.cc`, `hitSphere` disparaît. La scène devient une liste : la petite sphère, et une sphère énorme (rayon 100) en dessous, qui fait office de sol.

`rayColor` reçoit le monde en paramètre, par référence constante : elle le lit sans le copier. Elle ne connaît pas les sphères, seulement la liste et la fiche qu'elle renvoie. Ajouter une forme à la scène ne la touche donc pas.

Voici `src/main.cc` à cette étape : la scène se construit dans `main`, et la couleur ne dépend plus que de ce que le monde répond.

```cpp [src/main.cc] id=s04-main-cc
#include <iostream>
#include <limits>
#include <memory>
#include <optional>

#include "geometry/sphere.h"
#include "image/image.h"
#include "io/ppm.h"
#include "render/camera.h"
#include "scene/hittable_list.h"

namespace {

const double INFINITE_DISTANCE =
    std::numeric_limits<double>::infinity();

r3d::Color skyColor(const r3d::Ray& ray) {
    const r3d::Vec3 direction =
        r3d::unitVector(ray.direction());
    const double a = 0.5 * (direction.y + 1.0);
    const r3d::Color white{1.0, 1.0, 1.0};
    const r3d::Color blue{0.5, 0.7, 1.0};
    return (1.0 - a) * white + a * blue;
}

r3d::Color rayColor(const r3d::Ray& ray,
                    const r3d::HittableList& world) {
    const std::optional<r3d::SurfaceHit> hit =
        world.hit(ray, r3d::Interval{0.0, INFINITE_DISTANCE});
    if (hit.has_value()) {
        return 0.5 * (hit->normal + r3d::Color{1, 1, 1});
    }
    return skyColor(ray);
}

}  // namespace

int main() {
    r3d::HittableList world;
    world.add(std::make_shared<r3d::Sphere>(
        r3d::Point3{0, 0, -1}, 0.5));
    world.add(std::make_shared<r3d::Sphere>(
        r3d::Point3{0, -100.5, -1}, 100));

    const r3d::Camera camera(400, 16.0 / 9.0);
    r3d::Image image(camera.imageWidth(),
                     camera.imageHeight());

    for (int j = 0; j < image.height(); ++j) {
        for (int i = 0; i < image.width(); ++i) {
            const r3d::Ray ray = camera.rayForPixel(i, j);
            image.setPixel(i, j, rayColor(ray, world));
        }
    }

    r3d::writePpm(std::cout, image);
    return 0;
}
```

Le sol sort vert : sa normale pointe vers le haut, donc $y \approx 1$, et la sphère est posée au-dessus. Pense à ajouter `src/geometry/sphere.cc` et `src/scene/hittable_list.cc` à `r3d_core`.

### Les tests de la sphère et de la liste

Cinq propriétés à vérifier, dans deux fichiers, un par module. Les quatre cas de la sphère : touchée, ratée, derrière le rayon, touchée de l'intérieur. Et la propriété de la liste : « le plus proche gagne, quel que soit l'ordre ».

Le fichier `tests/sphere_test.cc` pose les quatre cas de la forme, avec la plage de distances qu'utilisera le rendu, `ANY_FORWARD`.

```cpp [tests/sphere_test.cc] id=s04-sphere-test
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>

#include <limits>
#include <optional>

#include "geometry/sphere.h"

using Catch::Matchers::WithinAbs;

namespace {

const double INFINITE_DISTANCE =
    std::numeric_limits<double>::infinity();
const r3d::Interval ANY_FORWARD{0.001, INFINITE_DISTANCE};

}  // namespace

TEST_CASE(
    "a ray aimed at a sphere hits "
    "its front face", "[sphere]") {
    const r3d::Sphere sphere(r3d::Point3{0, 0, -5}, 1.0);
    const r3d::Ray ray{
        r3d::Point3{0, 0, 0}, r3d::Vec3{0, 0, -1}};
    const std::optional<r3d::SurfaceHit> hit =
        sphere.intersect(ray, ANY_FORWARD);

    REQUIRE(hit.has_value());
    REQUIRE_THAT(hit->t, WithinAbs(4.0, 1e-12));
    REQUIRE(hit->frontFace);
    REQUIRE_THAT(hit->normal.z, WithinAbs(1.0, 1e-12));
}

TEST_CASE("a ray that misses returns nothing", "[sphere]") {
    const r3d::Sphere sphere(r3d::Point3{0, 0, -5}, 1.0);
    const r3d::Ray ray{
        r3d::Point3{0, 0, 0}, r3d::Vec3{0, 1, 0}};
    REQUIRE_FALSE(
        sphere.intersect(ray, ANY_FORWARD).has_value());
}

TEST_CASE("a sphere behind the ray is not hit", "[sphere]") {
    const r3d::Sphere sphere(r3d::Point3{0, 0, 5}, 1.0);
    const r3d::Ray ray{
        r3d::Point3{0, 0, 0}, r3d::Vec3{0, 0, -1}};
    REQUIRE_FALSE(
        sphere.intersect(ray, ANY_FORWARD).has_value());
}

TEST_CASE(
    "from inside, the far root is kept and "
    "the normal faces the ray",
    "[sphere]") {
    const r3d::Sphere sphere(r3d::Point3{0, 0, 0}, 2.0);
    const r3d::Ray ray{
        r3d::Point3{0, 0, 0}, r3d::Vec3{1, 0, 0}};
    const std::optional<r3d::SurfaceHit> hit =
        sphere.intersect(ray, ANY_FORWARD);

    REQUIRE(hit.has_value());
    REQUIRE_THAT(hit->t, WithinAbs(2.0, 1e-12));
    REQUIRE_FALSE(hit->frontFace);
    REQUIRE_THAT(hit->normal.x, WithinAbs(-1.0, 1e-12));
}
```

Chaque test écrit `r3d::Point3{...}` ou `r3d::Vec3{...}` en toutes lettres. Le C++ accepterait les accolades seules en devinant le type, mais on lit mieux ce qui est un point et ce qui est une direction.

Le fichier `tests/scene_test.cc` vérifie la liste. Une petite fonction `ballAt` fabrique les sphères pour que le test se lise d'un coup d'œil.

```cpp [tests/scene_test.cc] id=s04-scene-test
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>

#include <limits>
#include <memory>
#include <optional>

#include "geometry/sphere.h"
#include "scene/hittable_list.h"

using Catch::Matchers::WithinAbs;

namespace {

const double INFINITE_DISTANCE =
    std::numeric_limits<double>::infinity();
const r3d::Interval ANY_FORWARD{0.001, INFINITE_DISTANCE};

std::shared_ptr<r3d::Sphere> ballAt(double z) {
    return std::make_shared<r3d::Sphere>(
        r3d::Point3{0, 0, z}, 1.0);
}

}  // namespace

TEST_CASE(
    "the list returns the closest hit, whatever the order",
    "[scene]") {
    r3d::HittableList world;
    world.add(ballAt(-10));
    world.add(ballAt(-4));
    world.add(ballAt(-20));

    const r3d::Ray ray{
        r3d::Point3{0, 0, 0}, r3d::Vec3{0, 0, -1}};
    const std::optional<r3d::SurfaceHit> hit =
        world.hit(ray, ANY_FORWARD);
    REQUIRE(hit.has_value());
    REQUIRE_THAT(hit->t, WithinAbs(3.0, 1e-12));
}
```

`ballAt` renvoie un `std::shared_ptr<Sphere>`, et `add` attend un `std::shared_ptr<const Shape>`. La conversion est automatique : une sphère est une forme, et ajouter `const` est toujours permis. L'inverse, retirer le `const`, ne l'est pas.

### L'acné et le 0.001

Pourquoi `ANY_FORWARD` commence à 0.001 et pas à 0 ? Ça ne se voit pas encore, mais ça arrivera dès que les rayons rebondiront (section 06).

Un rayon qui repart d'une surface part du point d'impact $P$, calculé en flottant. Une fois sur deux, $P$ est très légèrement *sous* la surface. Le rayon suivant retouche alors la même surface en $t = 10^{-7}$. Il se croit dans l'ombre de lui-même.

Visuellement : des petits points noirs partout, comme une peau mal nettoyée. On appelle ça **shadow acne**. Le remède standard : ignorer les impacts trop proches, $t_{\min} = 0.001$. C'est un epsilon qui dépend de l'échelle de la scène. Pour des sphères de taille 1, c'est parfait. Pour une scène en millimètres, il faudrait l'ajuster.

::devlog-note{kicker="PIÈGE" tone="accent"}
Si ton rendu diffus est nettement plus sombre que celui du livre, avec une texture granuleuse, vérifie d'abord ce t_min. C'est le bug le plus fréquent de ce chapitre, et il ne produit aucune erreur.
::

::devlog-section{num="05" kicker="ANTIALIASING" title="Plusieurs rayons par pixel, une moyenne."}
::

Zoome sur le bord d'une sphère du rendu actuel : un escalier.

### D'où vient l'escalier

Reprends la fenêtre quadrillée du jour 1. Pour chaque case, on tend un seul fil, par son centre. Le fil touche la sphère ou il la rate : la case est entièrement sphère, ou entièrement ciel. Il n'y a pas de milieu.

Or un vrai pixel de capteur reçoit la lumière de **toute sa surface**. Si le bord de la sphère coupe la case en deux, la moitié de la lumière vient de la sphère, l'autre moitié du ciel. Le pixel devrait être à moitié gris.

L'escalier vient de là : on pose une question à deux réponses, dedans ou dehors, là où la vraie réponse est une proportion.

### Plusieurs fils, au hasard

Savoir exactement quelle part de la case est couverte, c'est calculer une intégrale sur la surface du pixel. En général, c'est impossible. On fait autrement : on **échantillonne**.

Au lieu d'un fil par le centre, on en tend plusieurs, chacun vers un point tiré au hasard dans la case, et on fait la moyenne de leurs couleurs. Si la moitié des fils touche la sphère, le pixel sort à peu près à moitié gris.

C'est la première apparition de Monte-Carlo dans le projet : remplacer une intégrale impossible par une moyenne de tirages aléatoires. Elle reviendra dans la section suivante, en bien plus important.

Pour mémoire :

::devlog-formula{label="Échantillonnage d'un pixel"}
$$
\text{couleur}(i, j) = \frac{1}{N} \sum_{k=1}^{N} \text{radiance}\big(\text{rayon par } (i + \delta x_k,\ j + \delta y_k)\big), \qquad \delta x_k, \delta y_k \in [-0.5,\ 0.5[
$$
::

::devlog-figure{n="03" caption="Avec 1 échantillon, un pixel est noir ou blanc. Avec N, il a N+1 gris possibles, mais coûte N fois plus"}
  :::demo-antialias
  :::
::

Ce que montre la démo :

- **1 échantillon** : centré, pas de hasard. L'escalier exact du rendu précédent.
- **4 à 16** : le bord se lisse, mais le bruit est visible. Deux pixels voisins couverts à 50 % peuvent sortir à 25 % et 75 %.
- **64** : les gris convergent vers la vraie couverture. Le bruit baisse en $1/\sqrt{N}$ : quatre fois plus de rayons pour diviser l'erreur par deux.

C'est **le** compromis du raytracing, et il ne fera que s'aggraver : chaque rayon primaire va bientôt engendrer jusqu'à 50 rebonds. Pour itérer, reste à 10-20 échantillons. Monte à 100+ seulement pour le rendu final.

### Le hasard, mais reproductible

Un ordinateur ne sait pas tirer au hasard. Il calcule une suite de nombres qui en ont l'air : chaque nombre se déduit du précédent par une formule fixe. C'est un générateur **pseudo-aléatoire**.

Le début de la suite dépend d'une valeur de départ, la **graine** (*seed*). Même graine, même suite, à chaque lancement. Autre graine, autre suite.

C'est exactement ce qu'on veut. Un rendu bruité qui change à chaque exécution est impossible à déboguer. Avec une graine fixe, même graine, même image, au bit près : un pixel aberrant qui apparaît une fois réapparaît à chaque fois, au même endroit.

Le livre commence avec `std::rand()`, puis propose un générateur de `<random>` caché dans une fonction `static`. On fait un pas de plus : une petite classe `Rng`, **passée explicitement** à qui en a besoin. Deux raisons :

- **Reproductible.** La graine est un réglage visible, pas un état caché au fond d'une fonction.
- **Prêt pour le multithread.** Un générateur global partagé entre threads est une data race : deux threads font avancer le même état en même temps. Au jour 3, chaque morceau d'image aura le sien, et il suffira de le passer en paramètre : rien d'autre ne changera.

Le moteur choisi est un Mersenne Twister : rapide, de bonne qualité statistique, et déterministe pour une graine donnée. `src/math/rng.h` l'emballe dans une classe qui ne répond qu'à deux questions : un nombre entre 0 et 1, un nombre entre deux bornes.

```cpp [src/math/rng.h] id=s05-rng-h
#pragma once

#include <cstdint>
#include <random>

namespace r3d {

class Rng {
public:
    explicit Rng(std::uint64_t seed) : engine_(seed) {}

    double uniform() { return distribution_(engine_); }
    double uniformBetween(double min, double max) {
        return min + (max - min) * uniform();
    }

private:
    std::mt19937_64 engine_;
    std::uniform_real_distribution<double> distribution_{
        0.0, 1.0};
};

}  // namespace r3d
```

Tirer un nombre fait avancer la suite : c'est une modification du générateur. Tout le code qui tire au hasard le recevra donc en prêt modifiable, jamais en lecture seule.

### La caméra déménage, et prend des réglages

Depuis le jour 1, la caméra vit dans `render/`. Elle déménage maintenant dans son propre dossier, `camera/`, au moment où elle prend des réglages. La raison tient à la question à laquelle elle répond : « quel rayon pour cet échantillon de pixel ? ». Elle ne parcourt pas l'image, ne calcule aucune couleur, n'écrit aucun fichier. Ce n'est pas du rendu, c'est un objectif.

L'autre raison, c'est ce qui l'attend. La caméra d'aujourd'hui est un modèle parmi d'autres : plus tard viendra une caméra à lentille mince, celle qui fait le flou de profondeur, et peut-être une orthographique. Ce jour-là, il faudra une interface `Camera` et plusieurs implémentations, et elles auront leur dossier tout prêt. Pas d'interface aujourd'hui : il n'y a qu'un modèle, et une interface sans deuxième cas ne ferait que deviner.

Deux changements dans la caméra. Elle apprend à tirer un rayon **au hasard dans le pixel** (`sampleRay`), et elle devient positionnable. Le second n'est pas nécessaire pour l'antialiasing, mais la scène finale en a besoin, et on préfère réécrire le constructeur une seule fois.

Les paramètres deviennent un `struct` de réglages avec des valeurs par défaut. Six arguments positionnels de types proches, c'est un appel illisible et une inversion garantie. Avec un `struct`, chaque valeur est nommée là où on la règle, et les valeurs par défaut sont écrites dans le type.

Une caméra positionnable a besoin de savoir où sont sa droite, son haut et son arrière, quelle que soit la direction où elle regarde. Ce repère se construit avec deux produits vectoriels, ce qu'annonçait le jour 1 : l'arrière est la direction de l'œil vu depuis le point visé, la droite est perpendiculaire à l'arrière et à la verticale du monde, le haut est perpendiculaire aux deux.

::devlog-formula{label="Repère de la caméra"}
$$
\mathbf{w} = \frac{\text{lookFrom} - \text{lookAt}}{\lVert \text{lookFrom} - \text{lookAt} \rVert} \quad \text{(vers l'arrière)}
$$

$$
\mathbf{u} = \frac{\mathbf{up} \times \mathbf{w}}{\lVert \mathbf{up} \times \mathbf{w} \rVert} \quad \text{(vers la droite)} \qquad \mathbf{v} = \mathbf{w} \times \mathbf{u} \quad \text{(vers le haut)}
$$

$$
h_{\text{viewport}} = 2 \tan\!\left(\frac{\text{FOV}}{2}\right) \cdot \lVert \text{lookFrom} - \text{lookAt} \rVert
$$
::

La focale vaut la distance de l'œil au point visé : le viewport passe par `lookAt`. Et la formule de la hauteur est l'inverse exact de celle du jour 1. Avec les réglages par défaut (90°, œil à l'origine, visée vers $-z$), on retombe sur le viewport de 2 de haut à 1 de distance, et un test le vérifie.

Reste à tirer un rayon au hasard dans la case. Le jour 1, on trouvait le centre de la case $(i, j)$ en marchant $i$ pas vers la droite et $j$ pas vers le bas depuis `pixel00`. On garde la même marche, avec des pas fractionnaires : on ajoute à $i$ et à $j$ un décalage tiré entre $-0.5$ et $0.5$. Le point tombe n'importe où dans la case, jamais chez la voisine.

Le header, `src/camera/camera.h`, pose les réglages et la nouvelle question, celle qui reçoit le générateur.

```cpp [src/camera/camera.h] id=s05-camera-h
#pragma once

#include "math/ray.h"
#include "math/rng.h"
#include "math/vec3.h"

namespace r3d {

struct CameraSettings {
    int imageWidth = 400;
    double aspectRatio = 16.0 / 9.0;
    double verticalFov = 90.0;
    Point3 lookFrom{0.0, 0.0, 0.0};
    Point3 lookAt{0.0, 0.0, -1.0};
    Vec3 up{0.0, 1.0, 0.0};
};

class Camera {
public:
    explicit Camera(const CameraSettings& settings);

    int imageWidth() const { return imageWidth_; }
    int imageHeight() const { return imageHeight_; }

    Ray rayForPixel(int i, int j) const;
    Ray sampleRay(int i, int j, Rng& rng) const;

private:
    int imageWidth_;
    int imageHeight_;
    Point3 center_;
    Point3 pixel00_;
    Vec3 pixelDeltaU_;
    Vec3 pixelDeltaV_;
};

}  // namespace r3d
```

`rayForPixel` reste : elle sert aux tests, et elle donne le rayon central exact.

Le corps, `src/camera/camera.cc`, construit d'abord le repère à partir des réglages, puis la même grille que le jour 1, orientée selon ce repère.

```cpp [src/camera/camera.cc] id=s05-camera-cc
#include "camera/camera.h"

#include <cmath>
#include <numbers>

namespace r3d {

namespace {

int computeImageHeight(int imageWidth, double aspectRatio) {
    const int height =
        static_cast<int>(imageWidth / aspectRatio);
    if (height < 1) {
        return 1;
    }
    return height;
}

}  // namespace

Camera::Camera(const CameraSettings& settings)
    : imageWidth_(settings.imageWidth),
      imageHeight_(computeImageHeight(settings.imageWidth,
                                      settings.aspectRatio)) {
    center_ = settings.lookFrom;

    const double fovRadians =
        settings.verticalFov * std::numbers::pi / 180.0;
    const double focalLength =
        (settings.lookFrom - settings.lookAt).length();
    const double viewportHeight =
        2.0 * std::tan(fovRadians / 2.0) * focalLength;
    const double pixelRatio =
        static_cast<double>(imageWidth_)
            / static_cast<double>(imageHeight_);
    const double viewportWidth = viewportHeight * pixelRatio;

    const Vec3 w =
        unitVector(settings.lookFrom - settings.lookAt);
    const Vec3 u = unitVector(cross(settings.up, w));
    const Vec3 v = cross(w, u);

    const Vec3 viewportU = viewportWidth * u;
    const Vec3 down = -v;
    const Vec3 viewportV = viewportHeight * down;

    pixelDeltaU_ = viewportU / imageWidth_;
    pixelDeltaV_ = viewportV / imageHeight_;

    const Point3 viewportCenter = center_ - focalLength * w;
    const Point3 upperLeft =
        viewportCenter - viewportU / 2.0 - viewportV / 2.0;
    const Vec3 halfPixel =
        0.5 * (pixelDeltaU_ + pixelDeltaV_);
    pixel00_ = upperLeft + halfPixel;
}

Ray Camera::rayForPixel(int i, int j) const {
    const Point3 pixelCenter =
        pixel00_ + i * pixelDeltaU_ + j * pixelDeltaV_;
    const Vec3 direction = pixelCenter - center_;
    return Ray{center_, direction};
}

Ray Camera::sampleRay(int i, int j, Rng& rng) const {
    const double offsetX = rng.uniform() - 0.5;
    const double offsetY = rng.uniform() - 0.5;
    const double sampleX = i + offsetX;
    const double sampleY = j + offsetY;
    const Point3 pixelSample =
        pixel00_ + sampleX * pixelDeltaU_
            + sampleY * pixelDeltaV_;
    const Vec3 direction = pixelSample - center_;
    return Ray{center_, direction};
}

}  // namespace r3d
```

`viewportV` pointe vers `down`, $-\mathbf{v}$ : c'est le même signe moins que le jour 1, celui qui met l'image à l'endroit. Et `sampleRay` modifie le générateur de l'appelant, pas la caméra. La caméra reste immuable, donc toujours partageable entre threads.

Le test de caméra du jour 1 est adapté à la nouvelle API, et gagne trois cas : les réglages par défaut reproduisent le jour 1, le rayon central vise bien `lookAt`, et un rayon échantillonné ne sort jamais de son pixel.

Pour le dernier, on reprend l'image de 4 × 2 pixels : chaque case mesure 1 × 1, et la première va de $x = -2$ à $x = -1$, de $y = 0$ à $y = 1$. Cent tirages, et aucun ne doit en sortir. Le tout est dans `tests/camera_test.cc`.

```cpp [tests/camera_test.cc] id=s05-camera-test
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>

#include "camera/camera.h"

using Catch::Matchers::WithinAbs;

namespace {

r3d::CameraSettings settingsFor(int width,
                                double aspectRatio) {
    r3d::CameraSettings settings;
    settings.imageWidth = width;
    settings.aspectRatio = aspectRatio;
    return settings;
}

}  // namespace

TEST_CASE(
    "image height follows the aspect ratio", "[camera]") {
    const r3d::Camera camera(settingsFor(400, 16.0 / 9.0));
    REQUIRE(camera.imageHeight() == 225);
}

TEST_CASE("image height is at least one pixel", "[camera]") {
    const r3d::Camera camera(settingsFor(10, 100.0));
    REQUIRE(camera.imageHeight() == 1);
}

TEST_CASE(
    "default settings reproduce "
    "the day 1 camera", "[camera]") {
    const r3d::Camera camera(settingsFor(4, 2.0));
    const r3d::Point3 p = camera.rayForPixel(0, 0).at(1.0);
    REQUIRE_THAT(p.x, WithinAbs(-1.5, 1e-12));
    REQUIRE_THAT(p.y, WithinAbs(0.5, 1e-12));
    REQUIRE_THAT(p.z, WithinAbs(-1.0, 1e-12));
}

TEST_CASE("the central ray points at lookAt", "[camera]") {
    r3d::CameraSettings settings = settingsFor(101, 1.0);
    settings.lookFrom = r3d::Point3{13, 2, 3};
    settings.lookAt = r3d::Point3{0, 0, 0};
    const r3d::Camera camera(settings);

    const r3d::Ray centerRay = camera.rayForPixel(50, 50);
    const r3d::Vec3 direction =
        r3d::unitVector(centerRay.direction());
    const r3d::Vec3 expected =
        r3d::unitVector(settings.lookAt - settings.lookFrom);
    REQUIRE_THAT(
        r3d::dot(direction, expected), WithinAbs(1.0, 1e-9));
}

TEST_CASE(
    "sampled rays stay inside their pixel", "[camera]") {
    const r3d::Camera camera(settingsFor(4, 2.0));
    r3d::Rng rng(1);
    for (int s = 0; s < 100; ++s) {
        const r3d::Point3 p =
            camera.sampleRay(0, 0, rng).at(1.0);
        REQUIRE(p.x >= -2.0);
        REQUIRE(p.x <= -1.0);
        REQUIRE(p.y >= 0.0);
        REQUIRE(p.y <= 1.0);
    }
}
```

Le déménagement touche trois endroits : les deux fichiers passent de `src/render/` à `src/camera/`, chaque `#include "render/camera.h"` devient `#include "camera/camera.h"` (dans `camera.cc` et dans le test), et dans `CMakeLists.txt`, `src/render/camera.cc` devient `src/camera/camera.cc` dans `r3d_core`.

### La couleur d'un rayon devient un intégrateur

Dans `main`, deux fonctions colorent encore les rayons : `skyColor` pour le dégradé, `rayColor` pour les normales. Autour d'elles, la double boucle sur les pixels. Le livre profite de ce chapitre pour sortir toute cette logique de `main`, et la range dans sa classe `camera`. On la sort aussi, mais en deux morceaux, parce qu'elle mélange deux métiers :

- **parcourir l'image** : chaque ligne, chaque pixel, chaque échantillon, puis la moyenne ;
- **calculer la couleur d'un rayon** : interroger la scène, décider de ce qu'on voit.

Ces deux morceaux n'ont pas la même raison de changer. Le parcours changera quand on découpera l'image en tuiles et en threads, au jour 3. Le calcul de couleur changera dès la section suivante, avec le diffus, puis avec les matériaux. Deux raisons de changer, deux modules : c'est le S de SOLID. Le parcours va dans `render/`, le calcul dans `integrator/`.

Un **intégrateur**, c'est le nom que pbrt donne à la partie qui calcule la lumière reçue le long d'un rayon. Le mot vient des maths : la couleur d'un pixel est une intégrale de la lumière qui arrive, et c'est ce module qui l'estime. Pour l'instant, il n'estime rien du tout : il colore par la normale. C'est un intégrateur de débogage, et il restera utile pour vérifier la géométrie.

Le ciel sort en premier, dans `src/integrator/sky.h`. Trois lignes de calcul appelées pour chaque rayon qui s'échappe : une fonction `inline` dans le header, comme les petites fonctions de `vec3.h`.

```cpp [src/integrator/sky.h] id=s05-sky-h
#pragma once

#include "math/ray.h"
#include "math/vec3.h"

namespace r3d {

inline Color skyColor(const Ray& ray) {
    const Vec3 direction = unitVector(ray.direction());
    const double a = 0.5 * (direction.y + 1.0);
    const Color white{1.0, 1.0, 1.0};
    const Color blue{0.5, 0.7, 1.0};
    return (1.0 - a) * white + a * blue;
}

}  // namespace r3d
```

Il vit dans `integrator/` parce que c'est l'intégrateur qui décide qu'un rayon perdu voit le ciel. Le jour où le fond deviendra réglable (une couleur unie, une image d'environnement), il deviendra un `Background` rangé dans la scène. Pas avant : pour l'instant, il n'y a qu'un ciel.

Puis `src/integrator/normals.h`. Une classe, une seule méthode, `radiance` : la lumière qui arrive le long de ce rayon (*radiance* est le terme physique, la luminance en français).

```cpp [src/integrator/normals.h] id=s05-normals-h
#pragma once

#include "math/ray.h"
#include "math/vec3.h"
#include "scene/hittable_list.h"

namespace r3d {

class NormalsIntegrator {
public:
    Color radiance(const Ray& ray,
                   const HittableList& world) const;
};

}  // namespace r3d
```

Pas de classe de base, pas de `virtual`. Il n'y a qu'un intégrateur : une interface écrite maintenant devinerait la signature du deuxième sans le connaître. On l'écrira quand il arrivera, à la section suivante, et on verra précisément ce qu'il exige de plus.

Le corps, `src/integrator/normals.cc`, est l'ancien `rayColor` de `main`, presque mot pour mot.

```cpp [src/integrator/normals.cc] id=s05-normals-cc
#include "integrator/normals.h"

#include <limits>
#include <optional>

#include "integrator/sky.h"

namespace r3d {

Color NormalsIntegrator::radiance(
        const Ray& ray,
        const HittableList& world) const {
    const double infinity =
        std::numeric_limits<double>::infinity();
    const std::optional<SurfaceHit> hit =
        world.hit(ray, Interval{0.0, infinity});
    if (!hit.has_value()) {
        return skyColor(ray);
    }
    return 0.5 * (hit->normal + Color{1.0, 1.0, 1.0});
}

}  // namespace r3d
```

`radiance` est `const` : calculer une couleur ne modifie pas l'intégrateur. Comme la caméra, il pourra être partagé entre threads sans précaution.

### La boucle va dans render

Reste le parcours. Les réglages du rendu suivent le même principe que ceux de la caméra : un `struct` avec des valeurs par défaut. Le header, `src/render/renderer.h`, tient en une fonction : une caméra, une scène, un intégrateur, des réglages, une image en sortie.

```cpp [src/render/renderer.h] id=s05-renderer-h
#pragma once

#include <cstdint>

#include "camera/camera.h"
#include "image/image.h"
#include "integrator/normals.h"
#include "scene/hittable_list.h"

namespace r3d {

struct RenderSettings {
    int samplesPerPixel = 10;
    std::uint64_t seed = 42;
};

Image render(const Camera& camera,
             const HittableList& world,
             const NormalsIntegrator& integrator,
             const RenderSettings& settings);

}  // namespace r3d
```

`render` reçoit l'intégrateur par son type concret, `NormalsIntegrator`. C'est assumé : il n'en existe pas d'autre. On note seulement le prix : au deuxième intégrateur, cette signature devra changer. Ce sera le signal que l'interface est due.

Dans `src/render/renderer.cc`, la seule vraie nouveauté est la troisième boucle, celle des échantillons. Le renderer ne sait pas comment une couleur se calcule : il tend un rayon, demande à l'intégrateur, additionne.

```cpp [src/render/renderer.cc] id=s05-renderer-cc
#include "render/renderer.h"

#include <iostream>

#include "math/rng.h"

namespace r3d {

Image render(const Camera& camera,
             const HittableList& world,
             const NormalsIntegrator& integrator,
             const RenderSettings& settings) {
    Image image(camera.imageWidth(), camera.imageHeight());
    Rng rng(settings.seed);
    const int samples = settings.samplesPerPixel;
    const double sampleScale = 1.0 / samples;

    for (int j = 0; j < image.height(); ++j) {
        std::clog << "\rLignes restantes : "
            << (image.height() - j) << ' ' << std::flush;
        for (int i = 0; i < image.width(); ++i) {
            Color sum{0.0, 0.0, 0.0};
            for (int s = 0; s < samples; ++s) {
                const Ray ray = camera.sampleRay(i, j, rng);
                sum = sum + integrator.radiance(ray, world);
            }
            image.setPixel(i, j, sampleScale * sum);
        }
    }
    std::clog << "\rTerminé.                 \n";
    return image;
}

}  // namespace r3d
```

On **additionne** les échantillons, et on divise une seule fois à la fin : multiplier par `sampleScale`, c'est diviser par le nombre d'échantillons. Une somme de cent couleurs dépasse largement 1 avant la division. C'est pour ça que les couleurs sont en `double` depuis le jour 1 : aucun plafond ne coupe la somme en route.

`src/main.cc` ne fait plus que composer : une scène, une caméra aux réglages par défaut, un intégrateur, des réglages de rendu, l'écriture du fichier. `skyColor`, `rayColor` et la boucle ont quitté `main`.

```cpp [src/main.cc] id=s05-main
#include <iostream>
#include <memory>

#include "camera/camera.h"
#include "geometry/sphere.h"
#include "integrator/normals.h"
#include "io/ppm.h"
#include "render/renderer.h"
#include "scene/hittable_list.h"

int main() {
    r3d::HittableList world;
    world.add(std::make_shared<r3d::Sphere>(
        r3d::Point3{0, 0, -1}, 0.5));
    world.add(std::make_shared<r3d::Sphere>(
        r3d::Point3{0, -100.5, -1}, 100));

    const r3d::Camera camera(r3d::CameraSettings{});
    const r3d::NormalsIntegrator integrator;

    r3d::RenderSettings settings;
    settings.samplesPerPixel = 100;

    const r3d::Image image =
        r3d::render(camera, world, integrator, settings);
    r3d::writePpm(std::cout, image);
    return 0;
}
```

La scène est de la donnée, la caméra un objectif, l'intégrateur la physique, et le renderer le moteur qui fait tourner le tout. Ajoute `src/integrator/normals.cc` et `src/render/renderer.cc` à `r3d_core`, recompile : même image qu'avant, bords lisses.

::devlog-section{num="06" kicker="LE DIFFUS" title="La lumière rebondit au hasard."}
::

Jusqu'ici, la couleur d'une sphère est inventée : rouge, ou normale en couleur. Maintenant, on **simule** la lumière.

### Une surface mate éparpille la lumière

Pose une feuille de papier sur une table et tourne autour : elle a la même apparence sous tous les angles. Une surface mate (plâtre, papier, tissu) renvoie la lumière qu'elle reçoit dans toutes les directions à la fois.

Le modèle en découle. Quand un rayon touche une surface diffuse, il repart dans une **direction aléatoire**, et la couleur vue est une fraction de ce que voit ce nouveau rayon.

C'est récursif. `trace(rayon)` appelle `trace(rayon_rebondi)`, qui appelle `trace(...)`, jusqu'à ce qu'un rayon s'échappe vers le ciel. Le ciel est la seule source de lumière de la scène.

On suit la lumière à l'envers, de l'œil vers la source. Chaque pixel est la moyenne de nombreux chemins tirés au hasard : c'est Monte-Carlo, cette fois au cœur du rendu.

### Quelle direction aléatoire ?

Première tentative du livre : une direction uniforme dans l'hémisphère au-dessus de la surface. Ça marche, mais c'est physiquement faux. Une vraie surface mate suit la **loi de Lambert** : elle renvoie plus de lumière autour de la normale, et de moins en moins vers l'horizon, proportionnellement à $\cos\theta$.

L'astuce élégante pour obtenir cette distribution sans aucune trigonométrie :

::devlog-formula{label="Diffus lambertien"}
$$
\text{direction} = \mathbf{n} + \text{vecteurUnitaireAléatoire}()
$$
::

Géométriquement : on pose une sphère unité tangente à la surface, centrée en $P + \mathbf{n}$. On tire un point au hasard **sur** cette sphère, et on vise ce point. Les directions proches de la normale sont plus probables, et la densité donne exactement du $\cos\theta$. La démo de la section suivante (onglet Lambert) montre ce cercle en pointillés et les rayons tirés.

Comment tirer un vecteur unitaire uniforme en 3D ? La méthode du livre : **rejet**. Tirer $x, y, z$ dans $[-1, 1]$, recommencer tant que le point est hors de la sphère unité, puis normaliser. Simple, et sans biais. Normaliser directement un point du cube donnerait trop de directions vers les coins.

La fonction rejoint `rng.h`, sous la classe. Elle ne sert que le hasard géométrique, et `math/` a le droit d'inclure `math/`. Voici `src/math/rng.h` dans sa version complète.

```cpp [src/math/rng.h] id=s06-rng-h
#pragma once

#include <cmath>
#include <cstdint>
#include <random>

#include "math/vec3.h"

namespace r3d {

class Rng {
public:
    explicit Rng(std::uint64_t seed) : engine_(seed) {}

    double uniform() { return distribution_(engine_); }
    double uniformBetween(double min, double max) {
        return min + (max - min) * uniform();
    }

private:
    std::mt19937_64 engine_;
    std::uniform_real_distribution<double> distribution_{
        0.0, 1.0};
};

inline Vec3 randomUnitVector(Rng& rng) {
    // Below 1e-160 the square root underflows and normalising
    // yields infinities.
    const double TOO_SMALL = 1e-160;
    while (true) {
        const double x = rng.uniformBetween(-1.0, 1.0);
        const double y = rng.uniformBetween(-1.0, 1.0);
        const double z = rng.uniformBetween(-1.0, 1.0);
        const Vec3 candidate{x, y, z};

        const double lengthSquared =
            candidate.lengthSquared();
        const bool insideUnitSphere = lengthSquared <= 1.0;
        if (insideUnitSphere && lengthSquared > TOO_SMALL) {
            return candidate / std::sqrt(lengthSquared);
        }
    }
}

}  // namespace r3d
```

Un détail invisible mais important : les trois tirages sont sur trois lignes, donc faits dans l'ordre $x$, $y$, $z$. Dans une seule expression comme `f(rng.uniform(), rng.uniform())`, C++ ne garantit pas toujours l'ordre d'évaluation, et la même graine pourrait donner des images différentes selon le compilateur. Une ligne par tirage règle la question.

::devlog-note{kicker="PIÈGE"}
Deux cas limites. Un point tiré presque au centre a une longueur proche de 0 : la normalisation explose en infinis, d'où le test 1e-160. Et si le vecteur aléatoire tombe pile à l'opposé de n, la direction vaut zéro. On le traitera dans le matériau, à la section suivante.
::

### La récursion doit s'arrêter

Un rayon entre deux sphères proches peut rebondir des dizaines de fois. Sans limite, la pile d'appels explose. On passe une **profondeur maximale** (`maxDepth = 50` chez le livre) et on la décrémente à chaque rebond.

Quand elle atteint zéro, on renvoie **noir**. Pourquoi noir et pas le ciel ? Parce qu'un rayon qui n'a toujours rien trouvé après 50 rebonds est piégé dans un recoin. Statistiquement, presque toute sa lumière a déjà été absorbée. Noir est la meilleure estimation, et ce n'est pas un hack : c'est ce qui crée les ombres de contact sous les sphères.

### L'atténuation, une multiplication

À chaque rebond, la surface absorbe une partie de la lumière. Une surface qui renvoie 50 % : on multiplie par $0.5$. En couleur, on multiplie composante par composante par l'**albédo**, la couleur de la surface :

::devlog-formula{label="Récursion"}
$$
\text{trace}(r, p) = \begin{cases} \text{noir} & \text{si } p \le 0 \\ \text{albédo} \times \text{trace}(\text{rebond},\ p - 1) & \text{si on touche un objet} \\ \text{ciel}(r) & \text{sinon} \end{cases}
$$
::

Après 3 rebonds sur des surfaces à 50 %, il reste 12,5 % de la lumière. Une sphère rouge $(0.8, 0.1, 0.1)$ sous une sphère bleue va teinter le dessous de la bleue en rose : c'est l'**illumination globale**, gratuite, sans une ligne de code spécifique. C'est souvent là qu'on comprend pourquoi les gens aiment le raytracing.

### L'acné, pour de vrai

La section 04 l'annonçait : c'est maintenant que l'acné apparaîtrait. Un rayon rebondi part du point d'impact $P$, calculé en flottant. Une fois sur deux, $P$ tombe très légèrement sous la surface. Le rebond retouche alors la même sphère à $t = 10^{-7}$, se croit dans sa propre ombre, et la surface se couvre de petits points noirs.

Le remède est le $t_{\min}$ à `0.001` : tout impact plus proche que ça est ignoré. C'est un epsilon à l'échelle de la scène, parfait pour des sphères de taille 1.

### Le deuxième intégrateur fait naître l'interface

Le diffus est une nouvelle façon de calculer la couleur d'un rayon : c'est un nouvel intégrateur. On ne touche pas à `NormalsIntegrator`, on en écrit un deuxième, `PathIntegrator` (*path tracing* : on suit un chemin de rebonds).

Le renderer doit maintenant pouvoir recevoir l'un ou l'autre. C'est le deuxième cas concret qu'on attendait : l'interface naît, et on peut l'écrire sans deviner, parce qu'on connaît les deux. Ce dont chacun a besoin :

- les normales : un rayon et la scène ;
- le diffus : un rayon, la scène, **et le générateur**, pour tirer la direction du rebond.

L'interface doit servir les deux, donc elle prend le générateur. Voici `src/integrator/integrator.h` :

```cpp [src/integrator/integrator.h] id=s06-integrator-h
#pragma once

#include "math/ray.h"
#include "math/rng.h"
#include "math/vec3.h"
#include "scene/hittable_list.h"

namespace r3d {

class Integrator {
public:
    virtual ~Integrator() = default;
    virtual Color radiance(const Ray& ray,
                           const HittableList& world,
                           Rng& rng) const = 0;
};

}  // namespace r3d
```

C'est la même forme que `Shape` à la section 04 : une méthode virtuelle pure (`= 0`), et un destructeur virtuel pour qu'un intégrateur détruit par une référence ou un pointeur vers `Integrator` soit détruit en entier. Une seule méthode : un intégrateur répond à « quelle lumière le long de ce rayon ? », rien d'autre.

Si tu viens de Three.js, c'est le rapport entre le `WebGLRenderer` et ses matériaux : il dessine un `MeshBasicMaterial` ou un `MeshStandardMaterial` sans changer une ligne de son code, parce que les deux respectent le même contrat.

`NormalsIntegrator` signe le contrat. Dans `src/integrator/normals.h` :

```cpp [src/integrator/normals.h] id=s06-normals-h
#pragma once

#include "integrator/integrator.h"

namespace r3d {

class NormalsIntegrator final : public Integrator {
public:
    Color radiance(const Ray& ray,
                   const HittableList& world,
                   Rng& rng) const override;
};

}  // namespace r3d
```

`final` : personne n'héritera de cet intégrateur. `override` fait vérifier au compilateur que la signature est bien celle de l'interface : une faute dans un paramètre devient une erreur de compilation, au lieu d'une deuxième méthode qui ne remplace rien.

Dans `src/integrator/normals.cc`, seule la signature change :

```cpp [src/integrator/normals.cc] id=s06-normals-cc
#include "integrator/normals.h"

#include <limits>
#include <optional>

#include "integrator/sky.h"

namespace r3d {

Color NormalsIntegrator::radiance(const Ray& ray,
                                  const HittableList& world,
                                  Rng&) const {
    const double infinity =
        std::numeric_limits<double>::infinity();
    const std::optional<SurfaceHit> hit =
        world.hit(ray, Interval{0.0, infinity});
    if (!hit.has_value()) {
        return skyColor(ray);
    }
    return 0.5 * (hit->normal + Color{1.0, 1.0, 1.0});
}

}  // namespace r3d
```

Le troisième paramètre, `Rng&`, n'a pas de nom. L'intégrateur des normales n'a pas de hasard : il reçoit le générateur parce que le contrat l'exige, et ne s'en sert pas. Un paramètre nommé mais jamais lu déclenche un avertissement avec `-Wextra` (*unused parameter*). Ne pas le nommer dit la vérité au compilateur comme au lecteur : reçu, volontairement ignoré.

### Le path tracer

Le nouvel intégrateur, `src/integrator/path.h` :

```cpp [src/integrator/path.h] id=s06-path-h
#pragma once

#include "integrator/integrator.h"

namespace r3d {

class PathIntegrator final : public Integrator {
public:
    explicit PathIntegrator(int maxDepth);

    Color radiance(const Ray& ray,
                   const HittableList& world,
                   Rng& rng) const override;

private:
    Color trace(const Ray& ray,
                const HittableList& world,
                int depth,
                Rng& rng) const;

    int maxDepth_;
};

}  // namespace r3d
```

Deux choix à expliquer.

**La profondeur maximale est dans le constructeur.** On aurait pu la ranger dans `RenderSettings`, à côté du nombre d'échantillons. Mais elle ne concerne pas le parcours de l'image : c'est un réglage de l'algorithme de lumière. L'intégrateur des normales n'a pas de rebond, il n'en ferait rien. Chaque réglage vit avec le code qui s'en sert : le renderer garde les échantillons et la graine, le path tracer garde sa profondeur.

**La récursion est privée.** `radiance` est le contrat public : un rayon, une scène, un générateur. La profondeur restante est un détail de l'algorithme, que le renderer n'a pas à connaître. `radiance` lance donc `trace`, la vraie fonction récursive, avec toute la profondeur permise.

Le corps, `src/integrator/path.cc`. Les trois cas de la formule sont là, dans l'ordre, et le $t_{\min}$ passe à `0.001`.

```cpp [src/integrator/path.cc] id=s06-path-cc
#include "integrator/path.h"

#include <limits>
#include <optional>

#include "integrator/sky.h"

namespace r3d {

PathIntegrator::PathIntegrator(int maxDepth)
    : maxDepth_(maxDepth) {}

Color PathIntegrator::radiance(const Ray& ray,
                               const HittableList& world,
                               Rng& rng) const {
    return trace(ray, world, maxDepth_, rng);
}

Color PathIntegrator::trace(const Ray& ray,
                            const HittableList& world,
                            int depth,
                            Rng& rng) const {
    if (depth <= 0) {
        return Color{0.0, 0.0, 0.0};
    }

    // t starts at 0.001, not 0: a bounced ray must not re-hit
    // the surface it leaves (shadow acne).
    const double infinity =
        std::numeric_limits<double>::infinity();
    const std::optional<SurfaceHit> hit =
        world.hit(ray, Interval{0.001, infinity});
    if (!hit.has_value()) {
        return skyColor(ray);
    }

    const Vec3 direction = hit->normal + randomUnitVector(rng);
    const Ray bounced{hit->point, direction};
    return 0.5 * trace(bounced, world, depth - 1, rng);
}

}  // namespace r3d
```

Le `0.5` est l'albédo gris de toutes les surfaces, écrit en dur. Il disparaîtra à la section suivante, quand chaque objet portera son matériau.

### Le renderer ne changera plus

Dans `src/render/renderer.h`, l'include et le type de l'intégrateur changent : `render` reçoit maintenant un `const Integrator&`.

```cpp [src/render/renderer.h] id=s06-renderer-h
#pragma once

#include <cstdint>

#include "camera/camera.h"
#include "image/image.h"
#include "integrator/integrator.h"
#include "scene/hittable_list.h"

namespace r3d {

struct RenderSettings {
    int samplesPerPixel = 10;
    std::uint64_t seed = 42;
};

Image render(const Camera& camera,
             const HittableList& world,
             const Integrator& integrator,
             const RenderSettings& settings);

}  // namespace r3d
```

Même changement de type dans la signature de `src/render/renderer.cc`. L'appel dans la boucle transmet le générateur du rendu :

```cpp [src/render/renderer.cc] id=s06-render-call
            for (int s = 0; s < samples; ++s) {
                const Ray ray = camera.sampleRay(i, j, rng);
                sum = sum
                    + integrator.radiance(ray, world, rng);
            }
```

C'est la dernière fois que `render` change pour une question de lumière. Le prochain intégrateur s'ajoutera par un nouveau fichier qui implémente `Integrator`, sans toucher au renderer : c'est le principe **ouvert / fermé**, le O de SOLID. Ouvert à l'extension, fermé à la modification. À la section 05, le renderer recevait un type concret ; il reçoit maintenant une abstraction, et il ignore combien d'implémentations existent.

Dans `src/main.cc`, l'include `integrator/normals.h` devient `integrator/path.h`, et l'intégrateur change de type :

```cpp [src/main.cc] id=s06-main
    const r3d::Camera camera(r3d::CameraSettings{});
    const r3d::PathIntegrator integrator(50);

    r3d::RenderSettings settings;
    settings.samplesPerPixel = 100;
```

Pour revoir les normales, il suffit de remettre `NormalsIntegrator` : une ligne, et rien d'autre ne bouge. Ajoute `src/integrator/path.cc` à `r3d_core`.

### Pourquoi l'image était trop sombre

Premier rendu diffus avec des sphères à 50 % de réflectance : l'image sort **beaucoup** trop sombre. Ce n'est pas un bug de rebond. C'est un bug d'encodage.

Nos calculs produisent de la lumière **linéaire** : 0.5, c'est physiquement la moitié des photons de 1.0. Mais les fichiers image (et l'écran) attendent des valeurs **encodées en gamma**.

Pourquoi pas linéaire ? À cause de l'œil. Il distingue très bien les nuances dans les sombres, beaucoup moins dans les clairs : passer de 1 % à 2 % de lumière saute aux yeux, passer de 91 % à 92 % ne se voit pas. Or un fichier n'a que 256 valeurs par canal. Les répartir à égalité sur la lumière physique en gaspillerait une bonne partie dans des clairs indiscernables, et laisserait des marches visibles dans les ombres. L'encodage gamma resserre les valeurs dans les sombres, là où l'œil les distingue.

L'écran défait cet encodage au moment d'afficher. Il applique grosso modo une puissance 2.2 : il affiche $\text{valeur}^{2.2}$. Si on écrit 0.5 tel quel, il affiche $0.5^{2.2} \approx 0.22$. Le gris à 50 % sort à 22 %.

La correction : appliquer l'inverse avant d'écrire. Le livre approxime le gamma à 2, donc l'inverse est une racine carrée :

::devlog-formula{label="Linéaire vers gamma 2"}
$$
\text{octet} = \left\lfloor 256 \cdot \operatorname{clamp}\!\left(\sqrt{\text{linéaire}},\ 0,\ 0.999\right) \right\rfloor
$$
::

::devlog-figure{n="04" caption="La même lumière linéaire, écrite telle quelle ou passée par une racine carrée. L'écran fait le carré"}
  :::schema-gamma
  :::
::

Si tu viens de Three.js, tu connais déjà : c'est ce que fait le renderer quand son espace de couleur de sortie est sRGB, ou la puissance $1/2.2$ qu'on applique à la main en fin de fragment shader. Deux règles qui valent pour toute la suite :

- **On calcule toujours en linéaire.** Moyenne des échantillons, multiplication par l'albédo, tout.
- **On convertit une seule fois, à l'écriture.** Corriger avant de moyenner les échantillons donne des bords d'antialiasing faux.

La conversion se fait donc dans `io/ppm.cc`, au seul endroit où les couleurs deviennent des octets. Le reste du moteur ne sait même pas que le gamma existe. Voici le haut de `src/io/ppm.cc` :

```cpp [src/io/ppm.cc] id=s06-ppm-cc
#include "io/ppm.h"

#include <algorithm>
#include <cmath>

namespace r3d {

namespace {

double linearToGamma(double linear) {
    if (linear <= 0.0) {
        return 0.0;
    }
    return std::sqrt(linear);
}

int toByte(double linear) {
    const double gamma = linearToGamma(linear);
    const double clamped = std::clamp(gamma, 0.0, 0.999);
    return static_cast<int>(256.0 * clamped);
}

}  // namespace
```

`writePpm`, en dessous, ne change pas.

Le test PPM du jour 1 doit suivre : $0.5$ linéaire ne donne plus 128. On prend $0.25$, dont la racine vaut exactement $0.5$. Dans `tests/image_test.cc` :

```cpp [tests/image_test.cc] id=s06-image-test
TEST_CASE("channels are gamma-encoded and clamped", "[ppm]") {
    r3d::Image image(1, 1);
    image.setPixel(0, 0, r3d::Color{1.3, -0.2, 0.25});

    std::ostringstream out;
    r3d::writePpm(out, image);

    REQUIRE(out.str() == "P3\n1 1\n255\n255 0 128\n");
}
```

La vraie courbe sRGB n'est pas une puissance pure (elle a un segment linéaire près du noir). Gamma 2 est une approximation suffisante. La vraie conversion sRGB tiendrait dans `linearToGamma`, sans toucher au reste.

::devlog-your-render{src="/renders/r3d/jour-2-diffus.png" alt="Une sphère grise mate posée sur un sol gris, éclairée par le ciel" caption="Rendu de référence · diffus à 50 %, 100 échantillons, profondeur 50, gamma 2"}
::

::devlog-section{num="07" kicker="MÉTAL ET VERRE" title="Un matériau, c'est une règle de rebond."}
::

Pose une lampe torche contre trois surfaces. Sur une feuille de papier, la tache de lumière s'étale : le papier renvoie la lumière dans tous les sens. Sur un miroir, le faisceau repart d'un bloc, de l'autre côté, comme une balle sur un mur. Dans un verre d'eau, il traverse, mais en se pliant.

Trois surfaces, trois réponses à la même question : **un rayon arrive ici, que devient-il ?** C'est tout ce qu'est un matériau dans un raytracer. Pas une couleur, pas une texture : une règle de rebond.

Jusqu'ici, il n'y avait qu'une règle, le diffus de la section 06, écrite en dur dans `PathIntegrator::trace`. Pour avoir du métal et du verre, il faut que **chaque objet décide** lui-même.

La réponse prend deux formes. Soit le rayon est absorbé, et il n'en reste rien. Soit il repart, avec une nouvelle direction et une atténuation : la part de lumière que la surface laisse passer, couleur par couleur.

Le livre renvoie ça avec deux paramètres de sortie et un booléen. J'ai repris `std::optional`, comme pour `intersect` : un matériau renvoie soit un `Scatter` complet (le rayon qui repart et son atténuation), soit rien. Un rayon absorbé est un `optional` vide, et il n'y a aucun moyen de lire une atténuation qui n'a jamais été écrite.

Du coup, l'intégrateur ne sait plus rien de Lambert : il demande au matériau. C'est le principe ouvert / fermé posé au jour 1. Un quatrième matériau s'ajoutera sans toucher à l'intégrateur, ni au renderer.

### Le matériau n'est pas dans la forme

Première question d'architecture : où ranger le matériau ? Le réflexe serait de le donner à la sphère, un membre de plus et un champ de plus dans `SurfaceHit`. C'est ce que fait le livre. Mais alors `geometry/` devrait connaître `material/`, et la sphère aurait deux raisons de changer : sa forme et sa matière.

Si tu viens de Three.js, tu connais déjà la bonne réponse : `new Mesh(geometry, material)`. La géométrie ne sait pas de quoi elle est faite, le matériau ne sait pas sur quoi il est posé, et c'est un troisième objet qui les associe. pbrt fait pareil et l'appelle `GeometricPrimitive`. On garde le mot : **`Primitive`**.

Ce troisième objet vit dans `scene/`, le dossier de ce qui assemble. Il a besoin d'une interface, parce que la liste d'objets devra ranger des primitives, et demain d'autres choses qui se laissent toucher. Voici `src/scene/hittable.h` :

```cpp [src/scene/hittable.h] id=s07-hittable-h
#pragma once

#include <memory>
#include <optional>

#include "geometry/shape.h"
#include "material/material.h"

namespace r3d {

struct HitRecord {
    SurfaceHit surface;
    const Material* material = nullptr;
};

class Hittable {
public:
    virtual ~Hittable() = default;
    virtual std::optional<HitRecord> hit(
            const Ray& ray,
            Interval rayT) const = 0;
};

using HittablePtr = std::shared_ptr<const Hittable>;

}  // namespace r3d
```

`HitRecord` ne recopie pas les champs de l'impact : il **contient** un `SurfaceHit`, tel que la forme l'a produit, et y ajoute l'adresse du matériau. La géométrie de l'impact d'un côté, la matière de l'autre.

Qui possède le matériau ? Pas l'impact. Un `HitRecord` naît à chaque intersection, des millions de fois par rendu, et meurt aussitôt. S'il partageait la propriété du matériau, chaque copie paierait un compteur à incrémenter puis décrémenter, de façon atomique. L'impact se contente donc de **désigner** le matériau, par son adresse. Ça ne coûte rien, et c'est sûr : l'impact vit toujours moins longtemps que la scène.

C'est la `Primitive` qui possède son matériau, et sa forme. Elle les partage : dix primitives peuvent pointer vers le même matériau « sol », ou la même forme habillée de deux matériaux. Et elle les reçoit en lecture seule, parce que rien ne change pendant le rendu. Le header, `src/scene/primitive.h` :

```cpp [src/scene/primitive.h] id=s07-primitive-h
#pragma once

#include <memory>

#include "scene/hittable.h"

namespace r3d {

class Primitive final : public Hittable {
public:
    Primitive(std::shared_ptr<const Shape> shape,
              std::shared_ptr<const Material> material);

    std::optional<HitRecord> hit(
            const Ray& ray,
            Interval rayT) const override;

private:
    std::shared_ptr<const Shape> shape_;
    std::shared_ptr<const Material> material_;
};

}  // namespace r3d
```

Et `src/scene/primitive.cc`, qui ne calcule rien : il demande l'intersection à la forme, et colle l'adresse du matériau sur la réponse.

```cpp [src/scene/primitive.cc] id=s07-primitive-cc
#include "scene/primitive.h"

#include <stdexcept>
#include <utility>

namespace r3d {

Primitive::Primitive(std::shared_ptr<const Shape> shape,
                     std::shared_ptr<const Material> material)
    : shape_(std::move(shape)), material_(std::move(material)) {
    if (!shape_ || !material_) {
        throw std::invalid_argument(
            "Primitive: shape and material are required");
    }
}

std::optional<HitRecord> Primitive::hit(const Ray& ray,
                                        Interval rayT) const {
    const std::optional<SurfaceHit> surface =
        shape_->intersect(ray, rayT);
    if (!surface.has_value()) {
        return std::nullopt;
    }
    return HitRecord{surface.value(), material_.get()};
}

}  // namespace r3d
```

Le constructeur refuse un pointeur nul. Une primitive sans matériau ferait planter l'intégrateur au premier rebond, loin de la ligne fautive. Mieux vaut une exception tout de suite, avec un message, au moment où la scène se construit.

::devlog-note{kicker="LA PREUVE"}
Va voir `src/geometry/sphere.h` et `sphere.cc` : ils n'ont **pas changé d'une ligne** depuis la section 04. On vient d'ajouter trois matériaux au moteur, et la sphère ne l'a pas su. `tests/sphere_test.cc` non plus. C'est exactement ce qu'on attendait de la séparation entre forme et matériau : le jour où une forme change, la matière ne bouge pas, et inversement.
::

### La liste devient un Hittable

À la section 04, `HittableList` rangeait des formes et renvoyait un `SurfaceHit`. Elle range maintenant des `Hittable` et renvoie un `HitRecord`. Et elle **est** elle-même un `Hittable` : du point de vue de l'intégrateur, une liste d'objets se touche comme un seul objet. Voici `src/scene/hittable_list.h` :

```cpp [src/scene/hittable_list.h] id=s07-hittable-list-h
#pragma once

#include <memory>
#include <vector>

#include "scene/hittable.h"

namespace r3d {

class HittableList final : public Hittable {
public:
    void add(HittablePtr object);

    std::optional<HitRecord> hit(
            const Ray& ray,
            Interval rayT) const override;

private:
    std::vector<HittablePtr> objects_;
};

}  // namespace r3d
```

Le corps, `src/scene/hittable_list.cc`, garde l'algorithme de la section 04 : un intervalle qui rétrécit à chaque impact trouvé. Seuls les types changent.

```cpp [src/scene/hittable_list.cc] id=s07-hittable-list-cc
#include "scene/hittable_list.h"

#include <utility>

namespace r3d {

void HittableList::add(HittablePtr object) {
    objects_.push_back(std::move(object));
}

std::optional<HitRecord> HittableList::hit(
        const Ray& ray,
        Interval rayT) const {
    std::optional<HitRecord> closestHit;
    double closestT = rayT.max;

    for (const HittablePtr& object : objects_) {
        const Interval searchRange{rayT.min, closestT};
        const std::optional<HitRecord> hit =
            object->hit(ray, searchRange);
        if (hit.has_value()) {
            closestHit = hit;
            closestT = hit->surface.t;
        }
    }
    return closestHit;
}

}  // namespace r3d
```

C'est ici que `Hittable` gagne sa place : `Primitive` est son premier cas, `HittableList` le deuxième. Et une liste peut contenir une autre liste, parce qu'elle n'attend que des `Hittable`. Demain, la structure d'accélération sera un troisième `Hittable`, et l'intégrateur ne fera pas la différence.

### Trois outils de plus dans Vec3

Les matériaux ont besoin de trois questions vectorielles : ce vecteur est-il presque nul ? Où repart un rayon sur un miroir ? Où va-t-il en traversant du verre ? Elles rejoignent `src/math/vec3.h`, sous `unitVector` :

```cpp [src/math/vec3.h] id=s07-vec3-h
inline bool nearZero(const Vec3& v) {
    const double EPSILON = 1e-8;
    return std::fabs(v.x) < EPSILON
        && std::fabs(v.y) < EPSILON
        && std::fabs(v.z) < EPSILON;
}

inline Vec3 reflect(const Vec3& v, const Vec3& n) {
    const double alongNormal = dot(v, n);
    return v - 2.0 * alongNormal * n;
}

inline Vec3 refract(const Vec3& unitV,
                    const Vec3& n,
                    double etaRatio) {
    const double cosTheta = std::fmin(dot(-unitV, n), 1.0);
    const Vec3 perpendicular =
        etaRatio * (unitV + cosTheta * n);
    const double parallelSquared =
        1.0 - perpendicular.lengthSquared();
    const double parallelLength =
        std::sqrt(std::fabs(parallelSquared));
    const Vec3 parallel = -parallelLength * n;
    return perpendicular + parallel;
}
```

Les deux formules sont expliquées juste en dessous. La démo les montre toutes les trois en coupe :

::devlog-figure{n="05" caption="Coupe 2D. Lambert disperse, le métal réfléchit (plus ou moins flou), le verre réfracte et réfléchit selon l'angle"}
  :::demo-scatter
  :::
::

### Le métal : réflexion

Lance une balle contre un mur, en biais. Ce qui la porte le long du mur continue comme avant. Ce qui la porte vers le mur s'inverse : elle repart en s'éloignant. Un miroir fait exactement ça avec un rayon.

On découpe donc le rayon incident $\mathbf{v}$ en deux morceaux : un le long de la normale, un parallèle à la surface. On garde le second, on retourne le premier.

Le morceau le long de la normale vaut $(\mathbf{v} \cdot \mathbf{n})\,\mathbf{n}$. Le retirer une fois aplatit le rayon contre la surface. Le retirer deux fois le renvoie de l'autre côté. Pour mémoire :

::devlog-formula{label="Réflexion"}
$$
\mathbf{r} = \mathbf{v} - 2 (\mathbf{v} \cdot \mathbf{n})\, \mathbf{n}
$$
::

Le signe se règle tout seul. $\mathbf{v}$ arrive *contre* la normale, donc $\mathbf{v} \cdot \mathbf{n}$ est négatif, et $-2(\mathbf{v} \cdot \mathbf{n})\,\mathbf{n}$ pousse bien vers l'extérieur. Une condition, en revanche : $\mathbf{n}$ doit mesurer 1. Sinon on retire trop, ou pas assez. Encore une raison de normaliser à la source.

**Le fuzz.** Un métal brossé n'est pas un miroir parfait : son reflet est flou. Pour l'imiter, on prend la direction réfléchie, ramenée à une longueur de 1, et on déplace sa pointe au hasard dans une petite boule de rayon `fuzz`. Pour mémoire :

::devlog-formula{label="Métal flou"}
$$
\mathbf{r}_{\text{flou}} = \frac{\mathbf{r}}{\lVert \mathbf{r} \rVert} + \text{fuzz} \cdot \text{vecteurUnitaireAléatoire}()
$$
::

Plus la boule est grosse, plus les rayons s'écartent du reflet parfait, plus l'image est floue. À $\text{fuzz} = 1$, certains rayons replongent **sous** la surface. On les absorbe : `scatter` renvoie un `optional` vide dès que $\mathbf{r}_{\text{flou}} \cdot \mathbf{n} \le 0$. Dans la démo, monte le fuzz avec un rayon rasant : les rayons en pointillés sont perdus.

Pourquoi ramener $\mathbf{r}$ à 1 avant d'ajouter le flou ? Parce que la boule a une taille fixe. Sur une flèche longue, elle dévie peu. Sur une flèche courte, elle dévie beaucoup. Sans normaliser, le flou dépendrait de la longueur du rayon incident, pas du métal.

### Le verre : réfraction

Plonge une paille dans un verre d'eau : elle a l'air cassée à la surface. La paille est droite. C'est la lumière qui se plie en passant de l'eau à l'air.

Elle se plie parce qu'elle change de vitesse. Imagine une voiture qui quitte la route en biais pour rouler dans le sable : la roue qui touche le sable en premier ralentit d'abord, et la voiture pivote. La lumière fait pareil en entrant dans un milieu où elle va moins vite.

Ce ralentissement se mesure par l'**indice de réfraction** $\eta$ : 1 pour le vide et l'air, 1.33 pour l'eau, 1.5 pour le verre, 2.4 pour le diamant. Plus l'écart d'indice est grand, plus le rayon se plie. Pour mémoire, la loi de Snell-Descartes relie les angles de part et d'autre :

::devlog-formula{label="Snell-Descartes"}
$$
\eta \sin\theta = \eta' \sin\theta'
$$
::

Pour construire le rayon réfracté sans jamais calculer d'angle, on le découpe encore en deux : une partie perpendiculaire à $\mathbf{n}$, une partie parallèle. La première se déduit du rayon incident et du rapport des indices. La seconde est ce qu'il faut pour que le tout mesure 1. Avec $\mathbf{v}$ unitaire et $\cos\theta = -\mathbf{v} \cdot \mathbf{n}$, pour mémoire :

::devlog-formula{label="Vecteur réfracté"}
$$
\mathbf{r}'_{\perp} = \frac{\eta}{\eta'} \left( \mathbf{v} + \cos\theta \, \mathbf{n} \right)
$$

$$
\mathbf{r}'_{\parallel} = -\sqrt{1 - \lVert \mathbf{r}'_{\perp} \rVert^2}\ \mathbf{n}
$$

$$
\mathbf{r}' = \mathbf{r}'_{\perp} + \mathbf{r}'_{\parallel}
$$
::

C'est exactement `refract`. Son seul réglage est le **rapport** $\eta/\eta'$, et c'est là que `frontFace` paie enfin :

- le rayon **entre** dans le verre (`frontFace = true`) : il passe de l'air au verre, rapport $1/\eta$ ;
- le rayon **sort** du verre (`frontFace = false`) : rapport $\eta/1$.

::devlog-note{kicker="PIÈGE" tone="accent"}
Inverser ce rapport ne produit aucune erreur : juste un verre qui a l'air faux, sans qu'on sache dire pourquoi. Vérifie dans la démo : la valeur « ratio $\eta$ » doit valoir environ $0.67$ quand $\mathbf{v}$ vient du dessus et $1.5$ quand il vient du dessous.
::

### Réflexion totale interne

Ouvre les yeux sous l'eau, au fond d'une piscine, et regarde la surface en biais. Au-delà d'un certain angle, tu ne vois plus le ciel : la surface devient un miroir qui renvoie le fond du bassin.

C'est le cas où le rayon voudrait sortir, mais ne peut pas. En passant d'un milieu dense à un milieu léger, il s'écarte de la normale. Plus il arrive en rasant, plus il s'écarte, jusqu'à ce que la loi demande un sinus plus grand que 1. Un sinus ne dépasse jamais 1 : **il n'y a pas de solution**. Physiquement, la lumière ne sort pas, elle est entièrement réfléchie vers l'intérieur. C'est ce qui fait briller les diamants et marcher la fibre optique.

Dans le code, on teste avant de réfracter : si $\text{rapport} \cdot \sin\theta > 1$, on réfléchit. Dans la démo, passe $\mathbf{v}$ sous la surface et incline-le : au-delà d'environ 42° pour $\eta = 1.5$, le rayon réfracté disparaît.

### Schlick : le verre est aussi un miroir

Regarde une vitre de face : elle est transparente. Regarde-la en rasant, ou regarde un lac au loin : elle reflète comme un miroir. **Plus on regarde en rasant, plus le verre réfléchit.** Même quand la réfraction est possible, une part de la lumière rebondit, et cette part dépend de l'angle.

Les équations de Fresnel donnent cette part exactement, mais elles sont lourdes. Christophe Schlick a proposé en 1994 une approximation que tout le monde utilise depuis. Elle part de la réflexion de face, $R_0$, environ 4 % pour du verre, et la fait monter vers 100 % quand le regard devient rasant. Pour mémoire :

::devlog-formula{label="Approximation de Schlick"}
$$
R_0 = \left( \frac{1 - \text{rapport}}{1 + \text{rapport}} \right)^2
$$

$$
R(\theta) = R_0 + (1 - R_0)(1 - \cos\theta)^5
$$
::

Reste un problème : un matériau ne renvoie qu'**un** rayon par appel à `scatter`. Comment faire 4 % de réflexion et 96 % de réfraction avec un seul rayon ? Monte-Carlo, encore. On tire un nombre au hasard, et on réfléchit s'il tombe sous $R$. Un rayon isolé est soit réfléchi, soit réfracté. Moyenné sur des dizaines d'échantillons par pixel, le mélange converge vers la bonne proportion.

Le verre, enfin, n'absorbe rien : son atténuation vaut $(1, 1, 1)$.

### Les trois matériaux

Le header `src/material/material.h` pose la question commune, puis les trois façons d'y répondre. Regarde ses inclusions : `geometry/shape.h` pour `SurfaceHit`, et des outils de `math/`. Rien de `scene/`. Un matériau voit le point touché, la normale et le côté, jamais la forme ni la scène.

```cpp [src/material/material.h] id=s07-material-h
#pragma once

#include <optional>

#include "geometry/shape.h"
#include "math/ray.h"
#include "math/rng.h"
#include "math/vec3.h"

namespace r3d {

struct Scatter {
    Ray ray;
    Color attenuation;
};

class Material {
public:
    virtual ~Material() = default;
    virtual std::optional<Scatter> scatter(
            const Ray& in,
            const SurfaceHit& hit,
            Rng& rng) const = 0;
};

class Lambertian final : public Material {
public:
    explicit Lambertian(const Color& albedo)
        : albedo_(albedo) {}

    std::optional<Scatter> scatter(const Ray& in,
                                   const SurfaceHit& hit,
                                   Rng& rng) const override;

private:
    Color albedo_;
};

class Metal final : public Material {
public:
    Metal(const Color& albedo, double fuzz);

    std::optional<Scatter> scatter(const Ray& in,
                                   const SurfaceHit& hit,
                                   Rng& rng) const override;

private:
    Color albedo_;
    double fuzz_;
};

class Dielectric final : public Material {
public:
    explicit Dielectric(double refractionIndex)
        : refractionIndex_(refractionIndex) {}

    std::optional<Scatter> scatter(const Ray& in,
                                   const SurfaceHit& hit,
                                   Rng& rng) const override;

private:
    double refractionIndex_;
};

}  // namespace r3d
```

Trois matériaux dans un seul fichier : ils partagent la même interface, ils sont courts, et on les lit ensemble. S'ils grossissaient (textures, émission), chacun aurait son fichier.

Le corps, `src/material/material.cc`, traduit les quatre sous-sections précédentes. Lance le pas à pas, un matériau par étape :

```cpp [src/material/material.cc] id=s07-material-cc
#include "material/material.h"

#include <cmath>

namespace r3d {

namespace {

double schlick(double cosine, double etaRatio) {
    const double ratio = (1.0 - etaRatio) / (1.0 + etaRatio);
    const double r0 = ratio * ratio;
    const double grazing = std::pow(1.0 - cosine, 5.0);
    return r0 + (1.0 - r0) * grazing;
}

}  // namespace

std::optional<Scatter> Lambertian::scatter(
        const Ray&,
        const SurfaceHit& hit,
        Rng& rng) const {
    Vec3 direction = hit.normal + randomUnitVector(rng);
    if (nearZero(direction)) {
        direction = hit.normal;
    }
    const Ray scattered{hit.point, direction};
    return Scatter{scattered, albedo_};
}

Metal::Metal(const Color& albedo, double fuzz)
    : albedo_(albedo), fuzz_(fuzz) {
    if (fuzz_ > 1.0) {
        fuzz_ = 1.0;
    }
}

std::optional<Scatter> Metal::scatter(const Ray& in,
                                      const SurfaceHit& hit,
                                      Rng& rng) const {
    const Vec3 reflected =
        reflect(in.direction(), hit.normal);
    const Vec3 fuzzOffset = fuzz_ * randomUnitVector(rng);
    const Vec3 direction = unitVector(reflected) + fuzzOffset;
    if (dot(direction, hit.normal) <= 0.0) {
        return std::nullopt;
    }
    const Ray scattered{hit.point, direction};
    return Scatter{scattered, albedo_};
}

std::optional<Scatter> Dielectric::scatter(
        const Ray& in,
        const SurfaceHit& hit,
        Rng& rng) const {
    double etaRatio = refractionIndex_;
    if (hit.frontFace) {
        etaRatio = 1.0 / refractionIndex_;
    }

    const Vec3 unitDirection = unitVector(in.direction());
    const double cosTheta =
        std::fmin(dot(-unitDirection, hit.normal), 1.0);
    const double sinTheta =
        std::sqrt(1.0 - cosTheta * cosTheta);

    const bool totalInternalReflection =
        etaRatio * sinTheta > 1.0;
    bool reflects = totalInternalReflection;
    if (!totalInternalReflection) {
        const double reflectance =
            schlick(cosTheta, etaRatio);
        reflects = reflectance > rng.uniform();
    }

    Vec3 direction;
    if (reflects) {
        direction = reflect(unitDirection, hit.normal);
    } else {
        direction =
            refract(unitDirection, hit.normal, etaRatio);
    }
    const Ray scattered{hit.point, direction};
    return Scatter{scattered, Color{1.0, 1.0, 1.0}};
}

}  // namespace r3d
```

Le diffus règle enfin le cas annoncé à la section 06 : un vecteur aléatoire exactement opposé à la normale donnerait une direction nulle, et des `NaN` au rebond suivant. Le métal plafonne son fuzz à 1 : au-delà, la boule de dispersion engloberait des directions entièrement sous la surface.

Le verre suit le texte dans l'ordre. La réflexion totale d'abord : si elle s'impose, inutile de tirer au sort. Sinon, le tirage de Schlick. S'il ne réfléchit pas, réfraction. Le nombre aléatoire n'est tiré que quand la réflexion totale n'a pas déjà décidé.

Ajoute `src/material/material.cc` et `src/scene/primitive.cc` à `r3d_core`.

### L'intégrateur passe au Hittable

L'interface de la section 06 prenait une `HittableList`. Elle prend maintenant n'importe quel `Hittable` : une liste aujourd'hui, une structure d'accélération demain. Un mot change dans `src/integrator/integrator.h`, et l'inclusion qui va avec :

```cpp [src/integrator/integrator.h] id=s07-integrator-h
#pragma once

#include "math/ray.h"
#include "math/rng.h"
#include "math/vec3.h"
#include "scene/hittable.h"

namespace r3d {

class Integrator {
public:
    virtual ~Integrator() = default;
    virtual Color radiance(const Ray& ray,
                           const Hittable& world,
                           Rng& rng) const = 0;
};

}  // namespace r3d
```

`path.h`, `normals.h` et `src/render/renderer.h` suivent, avec le même mot à la même place. Le renderer, lui, ne touche jamais à l'impact : il passe le monde à l'intégrateur sans l'ouvrir.

```cpp [src/render/renderer.h] id=s07-renderer-h
#pragma once

#include <cstdint>

#include "camera/camera.h"
#include "image/image.h"
#include "integrator/integrator.h"
#include "scene/hittable.h"

namespace r3d {

struct RenderSettings {
    int samplesPerPixel = 10;
    std::uint64_t seed = 42;
};

Image render(const Camera& camera,
             const Hittable& world,
             const Integrator& integrator,
             const RenderSettings& settings);

}  // namespace r3d
```

L'intégrateur des normales lit désormais la normale dans `hit->surface`. Le reste de `src/integrator/normals.cc` est celui de la section 06 :

```cpp [src/integrator/normals.cc] id=s07-normals-cc
#include "integrator/normals.h"

#include <limits>
#include <optional>

#include "integrator/sky.h"

namespace r3d {

Color NormalsIntegrator::radiance(const Ray& ray,
                                  const Hittable& world,
                                  Rng&) const {
    const double infinity =
        std::numeric_limits<double>::infinity();
    const std::optional<HitRecord> hit =
        world.hit(ray, Interval{0.0, infinity});
    if (!hit.has_value()) {
        return skyColor(ray);
    }
    const Vec3 normal = hit->surface.normal;
    return 0.5 * (normal + Color{1.0, 1.0, 1.0});
}

}  // namespace r3d
```

### La version finale du path tracer

Reste `src/integrator/path.cc`, où vit la récursion. Il a le droit de connaître les matériaux : il les reçoit par `scene/hittable.h`, qui est au-dessus de `material/` dans le graphe. Et il délègue :

```cpp [src/integrator/path.cc] id=s07-path-cc
#include "integrator/path.h"

#include <limits>
#include <optional>

#include "integrator/sky.h"

namespace r3d {

PathIntegrator::PathIntegrator(int maxDepth)
    : maxDepth_(maxDepth) {}

Color PathIntegrator::radiance(const Ray& ray,
                               const Hittable& world,
                               Rng& rng) const {
    return trace(ray, world, maxDepth_, rng);
}

Color PathIntegrator::trace(const Ray& ray,
                            const Hittable& world,
                            int depth,
                            Rng& rng) const {
    if (depth <= 0) {
        return Color{0.0, 0.0, 0.0};
    }

    // t starts at 0.001, not 0: a bounced ray must not re-hit
    // the surface it leaves (shadow acne).
    const double infinity =
        std::numeric_limits<double>::infinity();
    const std::optional<HitRecord> hit =
        world.hit(ray, Interval{0.001, infinity});
    if (!hit.has_value()) {
        return skyColor(ray);
    }

    const std::optional<Scatter> scattered =
        hit->material->scatter(ray, hit->surface, rng);
    if (!scattered.has_value()) {
        return Color{0.0, 0.0, 0.0};
    }
    const Color incoming =
        trace(scattered->ray, world, depth - 1, rng);
    return scattered->attenuation * incoming;
}

}  // namespace r3d
```

Le flux se lit de haut en bas. Trop profond : noir. Rien touché : le ciel. Absorbé : noir. Sinon, l'atténuation fois la lumière qu'apporte le rayon suivant, `incoming`. Le `0.5` en dur de la section 06 est devenu `scattered->attenuation`, la couleur du matériau.

L'appel `hit->material->scatter(ray, hit->surface, rng)` est le seul endroit du programme où la géométrie et la matière se rencontrent. Il se lit comme la phrase : le matériau de l'impact, appliqué à la surface de l'impact. L'impact sait quel matériau a été touché, le matériau sait quoi faire du rayon. Ni l'un ni l'autre n'a besoin de connaître le reste.

### La bulle : le rayon négatif

Une sphère de verre pleine agit comme une loupe et retourne l'image. Pour une **boule creuse**, une bulle de savon épaisse, on place une seconde sphère à l'intérieur. Deux méthodes :

- **L'ancienne astuce** (éditions précédentes du livre) : une sphère intérieure de **rayon négatif**. La surface est la même ($r^2$ ne change pas), mais la normale $(P - C)/r$ pointe vers l'intérieur. `frontFace` s'inverse, et la sphère se comporte comme une frontière verre → air.
- **La version actuelle** : une sphère intérieure normale, avec un matériau d'indice $1/1.5$. On modélise de l'air *dans* du verre : le rapport des indices fait le même travail, sans géométrie piégée.

Je garde la seconde, et c'est pour ça que le constructeur de `Sphere` ramène un rayon négatif à 0. Un rayon négatif est un mensonge dans la donnée : le jour où un autre code calcule une aire ou une boîte englobante avec $r$ (le jour 3, précisément), il casse. Remarque au passage que la bonne méthode est une affaire de **matériau** : avec `Primitive`, la sphère intérieure est une sphère ordinaire, seule sa matière dit « air ».

### Les tests

On teste les formules, pas le hasard : `reflect` inverse bien la composante normale, `refract` ne dévie pas un rayon perpendiculaire et respecte Snell-Descartes, et le diffus ne renvoie jamais de rayon sous la surface, même sur mille tirages. Le dernier test fabrique un `SurfaceHit` à la main : pas besoin de sphère ni de scène pour tester un matériau.

Les quatre cas vivent dans `tests/material_test.cc`, à ajouter à `r3d_tests` :

```cpp [tests/material_test.cc] id=s07-material-test
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>

#include <cmath>
#include <optional>

#include "material/material.h"
#include "math/vec3.h"

using Catch::Matchers::WithinAbs;
using r3d::Vec3;

TEST_CASE(
    "reflect mirrors the normal component", "[material]") {
    const Vec3 r =
        r3d::reflect(Vec3{1, -1, 0}, Vec3{0, 1, 0});
    REQUIRE_THAT(r.x, WithinAbs(1.0, 1e-12));
    REQUIRE_THAT(r.y, WithinAbs(1.0, 1e-12));
}

TEST_CASE(
    "refract does not bend a ray at normal incidence",
    "[material]") {
    const Vec3 r = r3d::refract(
        Vec3{0, -1, 0}, Vec3{0, 1, 0}, 1.0 / 1.5);
    REQUIRE_THAT(r.x, WithinAbs(0.0, 1e-12));
    REQUIRE_THAT(r.y, WithinAbs(-1.0, 1e-12));
}

TEST_CASE("refract follows Snell's law", "[material]") {
    const double incidence = 0.5;
    const Vec3 v{
        std::sin(incidence), -std::cos(incidence), 0};
    const Vec3 r = r3d::refract(v, Vec3{0, 1, 0}, 1.0 / 1.5);
    REQUIRE_THAT(
        1.0 * std::sin(incidence),
        WithinAbs(1.5 * r.x / r.length(), 1e-12));
}

TEST_CASE(
    "a lambertian surface scatters above the surface",
    "[material]") {
    const r3d::Lambertian material(r3d::Color{0.5, 0.5, 0.5});
    r3d::SurfaceHit hit;
    hit.point = r3d::Point3{0, 0, 0};
    hit.normal = r3d::Vec3{0, 1, 0};
    const r3d::Ray incoming{
        r3d::Point3{0, 1, 0}, r3d::Vec3{0, -1, 0}};
    r3d::Rng rng(3);

    for (int i = 0; i < 1000; ++i) {
        const std::optional<r3d::Scatter> scattered =
            material.scatter(incoming, hit, rng);
        REQUIRE(scattered.has_value());
        REQUIRE(r3d::dot(
            scattered->ray.direction(), hit.normal) >= 0.0);
    }
}
```

Côté scène, trois comportements : une primitive renvoie bien l'adresse de **son** matériau, elle refuse un matériau nul, et la liste renvoie l'impact le plus proche avec le bon matériau, quel que soit l'ordre d'ajout. Les sphères portent des couleurs différentes pour que le test sache laquelle a gagné. `tests/scene_test.cc`, dans sa version finale :

```cpp [tests/scene_test.cc] id=s07-scene-test
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>

#include <limits>
#include <memory>
#include <optional>
#include <stdexcept>

#include "geometry/sphere.h"
#include "material/material.h"
#include "scene/hittable_list.h"
#include "scene/primitive.h"

using Catch::Matchers::WithinAbs;

namespace {

const double INFINITE_DISTANCE =
    std::numeric_limits<double>::infinity();
const r3d::Interval ANY_FORWARD{0.001, INFINITE_DISTANCE};
const r3d::Ray DOWN_Z{
    r3d::Point3{0, 0, 0}, r3d::Vec3{0, 0, -1}};

std::shared_ptr<r3d::Primitive> ballAt(
        double z,
        const std::shared_ptr<const r3d::Material>& material) {
    const auto sphere = std::make_shared<r3d::Sphere>(
        r3d::Point3{0, 0, z}, 1.0);
    return std::make_shared<r3d::Primitive>(sphere, material);
}

}  // namespace

TEST_CASE(
    "a primitive reports the material of what was hit",
    "[scene]") {
    const auto grey = std::make_shared<r3d::Lambertian>(
        r3d::Color{0.5, 0.5, 0.5});
    const std::optional<r3d::HitRecord> hit =
        ballAt(-5, grey)->hit(DOWN_Z, ANY_FORWARD);

    REQUIRE(hit.has_value());
    REQUIRE(hit->material == grey.get());
    REQUIRE_THAT(hit->surface.t, WithinAbs(4.0, 1e-12));
}

TEST_CASE("a primitive needs a material", "[scene]") {
    const auto sphere = std::make_shared<r3d::Sphere>(
        r3d::Point3{0, 0, -5}, 1.0);
    REQUIRE_THROWS_AS(r3d::Primitive(sphere, nullptr),
                      std::invalid_argument);
}

TEST_CASE(
    "the list returns the closest hit, whatever the order",
    "[scene]") {
    const auto near = std::make_shared<r3d::Lambertian>(
        r3d::Color{1, 0, 0});
    const auto far = std::make_shared<r3d::Lambertian>(
        r3d::Color{0, 0, 1});
    r3d::HittableList world;
    world.add(ballAt(-10, far));
    world.add(ballAt(-4, near));
    world.add(ballAt(-20, far));

    const std::optional<r3d::HitRecord> hit =
        world.hit(DOWN_Z, ANY_FORWARD);
    REQUIRE(hit.has_value());
    REQUIRE_THAT(hit->surface.t, WithinAbs(3.0, 1e-12));
    REQUIRE(hit->material == near.get());
}
```

### La scène finale

Le livre termine par sa scène de couverture : un sol, une grille de 22 × 22 petites sphères aux matériaux tirés au sort, et trois grosses, une de chaque matériau.

Pour la cadrer, on utilise la caméra orientable de la section 05. Pense à un photographe : il pose son appareil quelque part (`lookFrom`), il vise un point (`lookAt`), et il sait où est le haut. De ces trois informations, la caméra déduit ses propres axes. Une flèche qui va de la cible vers l'œil. Une flèche vers la droite, perpendiculaire à cette visée et au haut du monde : un produit vectoriel. Une flèche vers le haut de l'image, perpendiculaire aux deux premières : un second produit vectoriel. La fenêtre de pixels se pose sur ces axes au lieu des axes du monde.

Ici, l'œil se place en $(13, 2, 3)$, vise l'origine, avec un champ de vision serré à 20°. Le livre ajoute aussi un flou de profondeur (*defocus blur*) : un disque d'ouverture autour de l'œil, rien de neuf côté théorie. Je le laisse de côté, la scène est lisible sans.

La scène a son propre générateur, avec sa propre graine : changer la graine du rendu ne déplace pas les sphères.

Chaque boule est une sphère habillée d'un matériau, soit deux objets et une `Primitive` pour les relier. Écrit à la main 480 fois, ce serait illisible : un petit helper, `ball(center, radius, material)`, fait l'assemblage. C'est l'équivalent de notre `new Mesh(new SphereGeometry(...), material)`.

`src/main.cc`, version finale du jour, construit cette scène, règle la caméra et l'intégrateur, et lance le rendu :

```cpp [src/main.cc] id=s07-main-cc
#include <iostream>
#include <memory>

#include "camera/camera.h"
#include "geometry/sphere.h"
#include "integrator/path.h"
#include "io/ppm.h"
#include "material/material.h"
#include "math/rng.h"
#include "render/renderer.h"
#include "scene/hittable_list.h"
#include "scene/primitive.h"

namespace {

using MaterialPtr = std::shared_ptr<const r3d::Material>;

std::shared_ptr<r3d::Primitive> ball(
        const r3d::Point3& center,
        double radius,
        const MaterialPtr& material) {
    const auto sphere =
        std::make_shared<r3d::Sphere>(center, radius);
    return std::make_shared<r3d::Primitive>(sphere, material);
}

r3d::Color randomColor(r3d::Rng& rng,
                       double min,
                       double max) {
    const double red = rng.uniformBetween(min, max);
    const double green = rng.uniformBetween(min, max);
    const double blue = rng.uniformBetween(min, max);
    return r3d::Color{red, green, blue};
}

MaterialPtr randomMaterial(r3d::Rng& rng, double choice) {
    if (choice < 0.8) {
        const r3d::Color first = randomColor(rng, 0, 1);
        const r3d::Color second = randomColor(rng, 0, 1);
        const r3d::Color albedo = first * second;
        return std::make_shared<r3d::Lambertian>(albedo);
    }
    if (choice < 0.95) {
        const r3d::Color albedo = randomColor(rng, 0.5, 1);
        const double fuzz = rng.uniformBetween(0, 0.5);
        return std::make_shared<r3d::Metal>(albedo, fuzz);
    }
    return std::make_shared<r3d::Dielectric>(1.5);
}

r3d::HittableList buildFinalScene() {
    r3d::HittableList world;
    r3d::Rng rng(7);

    const auto ground = std::make_shared<r3d::Lambertian>(
        r3d::Color{0.5, 0.5, 0.5});
    world.add(ball(r3d::Point3{0, -1000, 0}, 1000, ground));

    for (int a = -11; a < 11; ++a) {
        for (int b = -11; b < 11; ++b) {
            const double choice = rng.uniform();
            const double x = a + 0.9 * rng.uniform();
            const double z = b + 0.9 * rng.uniform();
            const r3d::Point3 center{x, 0.2, z};

            const double distanceToBigSphere =
                (center - r3d::Point3{4, 0.2, 0}).length();
            if (distanceToBigSphere <= 0.9) {
                continue;
            }
            world.add(
                ball(center, 0.2, randomMaterial(rng, choice)));
        }
    }

    const auto glass = std::make_shared<r3d::Dielectric>(1.5);
    const auto brown = std::make_shared<r3d::Lambertian>(
        r3d::Color{0.4, 0.2, 0.1});
    const auto mirror = std::make_shared<r3d::Metal>(
        r3d::Color{0.7, 0.6, 0.5}, 0.0);
    world.add(ball(r3d::Point3{0, 1, 0}, 1.0, glass));
    world.add(ball(r3d::Point3{-4, 1, 0}, 1.0, brown));
    world.add(ball(r3d::Point3{4, 1, 0}, 1.0, mirror));
    return world;
}

}  // namespace

int main() {
    const r3d::HittableList world = buildFinalScene();

    r3d::CameraSettings cameraSettings;
    cameraSettings.imageWidth = 400;
    cameraSettings.verticalFov = 20.0;
    cameraSettings.lookFrom = r3d::Point3{13, 2, 3};
    cameraSettings.lookAt = r3d::Point3{0, 0, 0};
    const r3d::Camera camera(cameraSettings);

    const r3d::PathIntegrator integrator(50);

    r3d::RenderSettings renderSettings;
    renderSettings.samplesPerPixel = 50;

    const r3d::Image image =
        r3d::render(camera, world, integrator, renderSettings);
    r3d::writePpm(std::cout, image);
    return 0;
}
```

Le produit de deux couleurs tirées au hasard tombe plus souvent sur des teintes sombres et saturées : c'est ce qui donne la palette du livre. Les deux couleurs sont tirées sur deux lignes séparées, pour la même raison d'ordre que `randomUnitVector`.

La scène compte environ 480 sphères, et chaque rayon les teste **toutes**. On compile et on lance, en Release cette fois : en Debug, compte plusieurs minutes.

```bash id=s07-release
cmake -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
ctest --test-dir build --output-on-failure
time ./build-release/r3d > final.ppm
```

::devlog-your-render{src="/renders/r3d/jour-2.png" alt="Scène finale du premier livre : des centaines de petites sphères et trois grosses, une diffuse, une en verre, une en métal" caption="Rendu de référence · 400 × 225 · 50 échantillons, profondeur 50 · environ 12 s sur un cœur d'Apple M1 Max"}
::

::devlog-section{num="08" kicker="RÉCAP" title="Ce qu'on a construit, et ce que ça coûte."}
::

Fin du premier livre. Le dépôt en fin de journée :

```
src/
├── main.cc                     scène finale (helper ball), caméra, intégrateur
├── math/
│   ├── vec3.h                  + nearZero, reflect, refract
│   ├── ray.h
│   ├── interval.h              [min, max], contains, surrounds
│   └── rng.h                   Rng (mt19937_64) + randomUnitVector
├── image/image.h, image.cc
├── io/ppm.h, ppm.cc            + linearToGamma
├── geometry/
│   ├── shape.h                 SurfaceHit, interface Shape
│   └── sphere.h, sphere.cc     équation du second degré (inchangée depuis §04)
├── material/material.h, .cc    Scatter, Lambertian, Metal, Dielectric
├── scene/
│   ├── hittable.h              HitRecord (SurfaceHit + Material*), Hittable
│   ├── primitive.h, .cc        une forme + un matériau
│   └── hittable_list.h, .cc    closest hit par intervalle qui rétrécit
├── camera/camera.h, camera.cc  CameraSettings, lookAt, sampleRay
├── integrator/
│   ├── integrator.h            interface Integrator
│   ├── sky.h                   skyColor, la seule lumière
│   ├── normals.h, .cc          debug : la normale en couleur
│   └── path.h, path.cc         path tracing récursif, délègue au matériau
└── render/renderer.h, .cc      parcourt les pixels, moyenne les échantillons
tests/                          25 tests : vec3, image, camera, sphere, scene, material
```

Et qui inclut qui. Chaque flèche descend, aucune ne remonte :

```
main → render → integrator → scene → material → geometry → math
render → camera, image
main → io → image
```

La règle à garder en tête : `geometry/` ne connaît pas les matériaux, `material/` ne connaît que `SurfaceHit`, et `render/` ne sait pas comment la lumière est calculée. Une inclusion qui remonterait ce graphe serait un bug d'architecture, même si elle compile.

Ce matin, il y avait un dégradé de ciel. Ce soir, il y a des sphères qui se reflètent les unes dans les autres, du verre qui retourne l'image, et un sol qui prend la couleur de ce qui l'entoure. Le tout tient en une idée : un rayon rebondit jusqu'à se perdre dans le ciel, et chaque surface décide de ce qu'elle garde au passage.

### Chaque interface a attendu son deuxième cas

Une interface coûte : un fichier de plus, un appel virtuel par utilisation, un niveau à traverser pour lire le code. On ne la paie que quand un deuxième cas concret la réclame. Le bilan du jour :

| Abstraction | 1er cas | 2e cas, qui l'a justifiée | Ce qu'elle a rapporté |
|---|---|---|---|
| `Integrator` | `NormalsIntegrator` (§05) | `PathIntegrator` (§06) | le renderer n'a plus changé depuis |
| `Hittable` | `Primitive` (§07) | `HittableList` (§07) | une liste se touche comme un objet ; demain, le BVH aussi |
| `Material` | `Lambertian` | `Metal`, `Dielectric` (§07) | un matériau de plus ne touche pas l'intégrateur |
| `Shape` | `Sphere` (§04) | `Triangle`, **demain** | la sphère n'a pas bougé quand les matériaux sont arrivés |

`Shape` est la seule à avoir devancé son deuxième cas, d'un jour. Le triangle est déjà au programme, et la séparation forme / matériau en avait besoin aujourd'hui : c'est elle qui a laissé la sphère intacte.

### Ce qui est prévu, et pas encore écrit

Quatre coutures sont sur la carte, mais n'existent pas, parce qu'elles n'ont qu'un cas :

- **`Film`**, dans `render/` : accumuler les échantillons par pixel, puis produire l'`Image`. Aujourd'hui, le renderer fait sa moyenne lui-même, en trois lignes. Le jour où il faudra accumuler autrement (rendu progressif, plusieurs threads qui écrivent), il sortira.
- **`Scene`**, dans `scene/` : le monde, le fond, plus tard les lumières. Aujourd'hui, le monde est un `Hittable` et le fond un dégradé fixe, `skyColor`. Un deuxième fond (couleur unie, environnement) ou une première lumière, et `Scene` naîtra.
- **L'interface `Camera`** : une seule caméra, perspective. Le flou de profondeur ou une vue orthographique en feraient un deuxième modèle.
- **`app/`** : `main.cc` tient encore à la racine de `src/`. Quand il y aura plusieurs scènes prêtes et des options en ligne de commande, il déménagera.

Quatre décisions comptent pour la suite :

- **`std::optional` partout où le livre utilisait des paramètres de sortie** : `intersect`, `hit` et `scatter` renvoient soit une valeur complète, soit rien.
- **Propriété explicite** : les primitives possèdent forme et matériau (`shared_ptr<const ...>`), les impacts désignent le matériau (`const Material*`). Pas de compteur atomique dans la boucle chaude.
- **Le générateur aléatoire est un paramètre**, jamais un global. Au jour 3, c'est ce qui rendra le multithread trivial et l'image déterministe.
- **Le gamma vit dans `io/`**, au seul endroit où les couleurs deviennent des octets.

Et le chiffre à battre : environ 12 secondes pour 400 × 225 à 50 échantillons, sur un seul cœur. Le livre rend la même scène en 1200 × 675 à 500 échantillons : quatre-vingt-dix fois plus de rayons, soit une vingtaine de minutes ici.

Demain : des triangles, des fichiers OBJ, et surtout la vitesse. Chaque rayon teste chaque objet, et un seul cœur travaille. Il va falloir arrêter les deux.
