---
num: "05"
slug: "03-triangles-obj-performance"
series: "R3D"
title: "Des triangles, un fichier OBJ, et de la vitesse."
lede: "Le livre s'arrête aux sphères. Pour rendre un vrai modèle sorti de Blender, il faut savoir toucher un triangle, savoir lire un fichier OBJ, et arrêter de tester seize mille triangles par rayon. Tout le code, et des chiffres mesurés : huit mille fois plus rapide à la fin de la journée."
publishDate: 2026-11-20
readingTime: 49
tags:
  - "C++"
  - "Raytracing"
  - "Triangles"
  - "Multithreading"
  - "BVH"
sections:
  - num: "01"
    kicker: "ARCHITECTURE"
  - num: "02"
    kicker: "LE TRIANGLE"
  - num: "03"
    kicker: "LE FORMAT OBJ"
  - num: "04"
    kicker: "MULTITHREAD"
  - num: "05"
    kicker: "MESURER"
  - num: "06"
    kicker: "BVH"
  - num: "07"
    kicker: "RÉCAP"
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
    text: "Dans le code C++ : le « et » logique, vrai si les deux conditions sont vraies ; si la première est fausse, la seconde n'est pas évaluée. Dans une commande shell : lance la commande de droite seulement si celle de gauche a réussi."
    example: "u >= 0.0 && v >= 0.0 && u + v <= 1.0 : les trois poids sont positifs."
  CMAKE_BUILD_TYPE:
    text: "Le mode de compilation. Debug garde de quoi déboguer et n'optimise pas, Release optimise et rend le programme beaucoup plus rapide."
    example: "cmake -B build -DCMAKE_BUILD_TYPE=Release"
  add_library:
    text: "Déclare une bibliothèque : un ensemble de fichiers compilés une fois, que d'autres programmes du projet peuvent utiliser."
    example: "add_library(r3d_core STATIC ...) : le moteur, partagé par r3d et r3d_tests."
  STATIC:
    text: "Une bibliothèque statique : son code compilé est copié dans chaque programme qui l'utilise. Il faut au moins un fichier .cc à compiler."
    example: "Sans aucun fichier : « No SOURCES given to target »."
  target_include_directories:
    text: "Dit au compilateur où chercher les fichiers inclus pour cette cible."
    example: "src : #include \"math/vec3.h\" trouve src/math/vec3.h."
  PUBLIC:
    text: "Le réglage s'applique à la cible elle-même et à tout ce qui l'utilise. Un programme lié à r3d_core hérite de ses dossiers d'include et de ses avertissements."
  target_compile_options:
    text: "Ajoute des options passées au compilateur pour cette cible, ici les avertissements."
  CXX_COMPILER_ID:
    text: "Le nom du compilateur utilisé. La construction $<$<CXX_COMPILER_ID:...>:...> n'ajoute les options que si le compilateur correspond : chaque compilateur a sa propre syntaxe."
    example: "GCC et Clang comprennent -Wall, MSVC comprend /W4."
  -Wall:
    text: "Active les avertissements courants : variable inutilisée, comparaison douteuse, valeur jamais initialisée."
  -Wextra:
    text: "Active des avertissements supplémentaires, que -Wall ne couvre pas. Par exemple un paramètre de fonction jamais utilisé."
  -Wpedantic:
    text: "Signale tout ce qui sort du C++ standard, même accepté par ce compilateur. Le code reste portable."
  /W4:
    text: "Le niveau d'avertissement élevé du compilateur de Microsoft, l'équivalent de -Wall -Wextra."
  add_executable:
    text: "Déclare un programme : des fichiers compilés et assemblés en un exécutable qu'on peut lancer."
    example: "add_executable(r3d src/main.cc) produit build/r3d."
  target_link_libraries:
    text: "Branche une bibliothèque sur une cible. La cible peut alors appeler son code et hérite de ses réglages PUBLIC."
    example: "target_link_libraries(r3d PRIVATE r3d_core)"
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
  "||":
    text: "Le « ou » logique : vrai si au moins une des deux conditions est vraie. Si la première est vraie, la seconde n'est même pas évaluée."
    example: "width <= 0 || height <= 0 : l'une des deux dimensions est mauvaise."
  <=:
    text: "Inférieur ou égal."
    example: "width <= 0 est vrai pour 0 et pour -5."
  for:
    text: "Une boucle en trois parties : le départ, la condition pour continuer, le pas. Le bloc est répété tant que la condition est vraie."
    example: "for (int y = 0; y < h; ++y) : y vaut 0, 1, 2… jusqu'à h - 1."
  ++:
    text: "Ajoute 1 à une variable. C'est le pas habituel d'une boucle."
    example: "++y : y passe de 3 à 4."
  std::vector:
    text: "Un tableau qui gère lui-même sa mémoire : il peut changer de taille, et sa mémoire est libérée toute seule quand il disparaît. Les cases sont rangées côte à côte."
    example: "std::vector<Color> : un tableau de couleurs."
  throw:
    text: "Lève une erreur et interrompt la fonction immédiatement. Si personne ne l'attrape, le programme s'arrête avec le message."
    example: "throw std::invalid_argument(\"...\") : refuser un argument invalide."
  std::invalid_argument:
    text: "Le type d'erreur standard pour dire « l'argument qu'on m'a donné n'a pas de sens ». Il transporte un message lisible."
    example: "Image(0, 10) lève std::invalid_argument."
  std::size_t:
    text: "Le type entier fait pour compter des cases et mesurer des tailles. Il ne peut pas être négatif, et il est assez grand pour la mémoire de la machine."
    example: "Un std::vector donne sa taille en std::size_t."
  static_cast:
    text: "Convertit une valeur vers un autre type, de façon explicite et visible. Entre chevrons, le type d'arrivée."
    example: "static_cast<int>(2.9) vaut 2 : la partie décimale est coupée."
  <<:
    text: "Sur un flux, verse la valeur de droite dans le flux de gauche. Les envois s'enchaînent dans l'ordre."
    example: "out << 255 << ' ' << 0 écrit « 255 0 »."
  \n:
    title: "\\n : le retour à la ligne"
    text: "Deux caractères dans le code, un seul dans le fichier : le saut de ligne."
    example: "out << \"255\\n\" écrit 255 puis passe à la ligne."
  std::string:
    text: "Une chaîne de caractères qui gère sa propre mémoire."
    example: "const std::string expected = \"P3\\n...\";"
  REQUIRE:
    text: "Vérifie qu'une condition est vraie. Si elle est fausse, le test s'arrête et affiche les deux côtés de la comparaison."
    example: "REQUIRE(out.str() == expected)"
  REQUIRE_THROWS_AS:
    text: "Vérifie qu'une expression lève bien une erreur, et que cette erreur est du type attendu."
    example: "REQUIRE_THROWS_AS(r3d::Image(0, 10), std::invalid_argument)"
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
  open:
    text: "Commande macOS : ouvre un fichier avec l'application par défaut. Aperçu sait lire le format PPM."
    example: "open image.ppm"
  find_package:
    text: "Demande à CMake de trouver une bibliothèque installée sur la machine et de fournir une cible prête à lier. Ici, la bibliothèque de threads du système."
    example: "find_package(Threads REQUIRED) : sous Linux, trouve pthread ; sous macOS, sait qu'il n'y a rien à ajouter."
  REQUIRED:
    text: "Rend la recherche de find_package obligatoire : si la bibliothèque manque, la configuration s'arrête tout de suite avec un message clair."
    example: "Sans REQUIRED, CMake continue, et l'erreur arrive bien plus tard, à l'édition de liens."
  Threads::Threads:
    text: "La cible fournie par find_package(Threads). La lier suffit pour que std::thread fonctionne, quelle que soit la plateforme."
    example: "Sans elle, sous Linux : « undefined reference to pthread_create »."
  final:
    text: "Interdit qu'une autre classe hérite de celle-ci. Un triangle est une feuille de la hiérarchie, rien ne le spécialise."
    example: "class Smooth : public Triangle ne compile plus."
  public Shape:
    title: ": public Shape, l'héritage"
    text: "Déclare que Triangle est une Shape : il promet de fournir intersect, et peut être rangé partout où une Shape est attendue, par exemple dans une Primitive."
    example: "class Triangle final : public Shape"
  public Hittable:
    title: ": public Hittable, l'héritage"
    text: "Déclare que la classe est un Hittable, un objet de scène qu'un rayon peut toucher. Primitive, HittableList et BvhNode le sont tous les trois."
    example: "class BvhNode final : public Hittable : un nœud de l'arbre se range dans un autre nœud."
  Hittable:
    text: "L'interface de scène du jour 2 : un objet qu'un rayon peut toucher, matériau compris. Une seule méthode, hit, qui renvoie un HitRecord."
    example: "Primitive, HittableList et BvhNode sont trois Hittable ; l'intégrateur les interroge sans savoir lequel est lequel."
  HitRecord:
    text: "Le compte rendu d'un impact côté scène : la SurfaceHit de la forme touchée, plus l'adresse de son matériau."
    example: "hit->surface.t, hit->material"
  SurfaceHit:
    text: "Le compte rendu géométrique d'un impact : point, normale, distance t, face avant ou arrière. Pas de matériau : c'est ce que rend une Shape."
    example: "hit->t, hit->normal, hit->frontFace"
  Primitive:
    text: "L'objet de scène qui associe une forme et un matériau. Il ne calcule rien lui-même : il demande l'impact à la forme et y ajoute son matériau."
    example: "place(triangle, clay)"
  HittablePtr:
    text: "Un alias de type pour std::shared_ptr<const Hittable>, posé au jour 2. Le type ne change pas, seule l'écriture raccourcit."
    example: "std::vector<HittablePtr> objects;"
  std::move:
    text: "Signale qu'on n'a plus besoin d'une valeur : son contenu peut être déplacé au lieu d'être copié. Pour un shared_ptr, on passe la propriété sans toucher au compteur."
    example: "Primitive(std::move(shape), std::move(material))"
  <utility>:
    text: "L'en-tête de la bibliothèque standard qui fournit std::move."
    example: "#include <utility>"
  <stdexcept>:
    text: "L'en-tête des exceptions standard, dont std::runtime_error et std::invalid_argument."
    example: "Sans lui : « no member named runtime_error in namespace std »."
  Interval:
    text: "Un intervalle de distances [min, max] le long du rayon. Seuls les impacts dedans comptent : trop près, c'est de l'acné ; plus loin que l'objet déjà touché, c'est caché."
    example: "Interval{0.001, infini} : tout ce qui est devant le rayon, sauf la surface d'où il part."
  surrounds:
    text: "Méthode d'Interval : vrai si la valeur est strictement entre min et max. C'est elle qui écarte un impact trop proche ou trop lointain."
    example: "Interval{0.001, 10}.surrounds(1e-12) est faux : la réintersection parasite est rejetée."
  std::shared_ptr:
    text: "Un pointeur partagé : plusieurs objets tiennent le même matériau, qui est détruit quand le dernier le lâche. Des milliers de triangles d'un maillage partagent ainsi un seul matériau."
    example: "std::shared_ptr<const Material> : partagé, et personne ne peut le modifier."
  std::optional:
    text: "Une valeur qui peut être absente. intersect renvoie un SurfaceHit quand le rayon touche, et rien quand il rate, sans valeur bidon."
    example: "std::optional<SurfaceHit> : soit un impact, soit std::nullopt."
  std::nullopt:
    text: "Le « rien » d'un std::optional. Le renvoyer, c'est dire : pas d'impact."
    example: "return std::nullopt; dès que le rayon est parallèle au plan."
  override:
    text: "Indique que la méthode remplace celle de l'interface (Shape, Hittable ou Integrator). Le compilateur vérifie que la signature correspond exactement."
    example: "Oublier un const dans la signature : « marked 'override', but does not override »."
  std::fabs:
    text: "La valeur absolue d'un nombre à virgule. Sert à rejeter un déterminant proche de zéro, qu'il soit positif ou négatif."
    example: "std::fabs(-1e-10) vaut 1e-10, sous l'epsilon : rayon parallèle."
  bool:
    text: "Un type qui ne vaut que vrai ou faux. Donner un nom à une condition, comme insideTriangle, la rend lisible."
    example: "const bool insideTriangle = u >= 0.0 && …;"
  ">=":
    text: "Supérieur ou égal. Un poids barycentrique nul compte comme dedans : le point est sur une arête."
    example: "u >= 0.0 accepte un impact pile sur l'arête AC."
  "!":
    text: "Le « non » logique : retourne vrai en faux et faux en vrai."
    example: "!insideTriangle : le point est hors du triangle."
  std::numeric_limits:
    text: "Donne les valeurs extrêmes d'un type numérique : le plus grand, le plus petit, l'infini."
    example: "std::numeric_limits<double>::max() est le plus grand double représentable."
  infinity():
    text: "L'infini du type double. Comparé à n'importe quelle distance, il est plus grand : parfait pour un intervalle sans limite lointaine."
    example: "std::numeric_limits<double>::infinity()"
  ->:
    title: "-> : accéder à travers"
    text: "Accède à un membre de ce qui est pointé ou contenu. Sur un std::optional, hit->t lit le t du SurfaceHit qu'il contient."
    example: "hit->t sur un optional vide : comportement indéfini, d'où le REQUIRE(hit.has_value()) avant."
  has_value():
    text: "Demande à un std::optional s'il contient une valeur. Pour hit, c'est la question : le rayon a-t-il touché ?"
    example: "REQUIRE(hit.has_value()); arrête le test proprement si le rayon a raté."
  REQUIRE_FALSE:
    text: "Macro Catch2 : le test échoue si la condition est vraie. Un std::optional vide vaut faux, donc REQUIRE_FALSE(hit) vérifie que le rayon rate."
    example: "REQUIRE_FALSE(TRIANGLE.hit(leftOfEdge, ANY_FORWARD));"
  else:
    text: "La branche suivie quand la condition du if est fausse. Enchaîné avec un autre if, il permet d'aiguiller entre plusieurs cas."
    example: "if (keyword == \"v\") … else if (keyword == \"vn\") … : un mot-clé, une branche."
  while:
    text: "Répète un bloc tant que la condition reste vraie. Idéal quand on ne sait pas d'avance combien de tours il faudra, comme le nombre de lignes d'un fichier."
    example: "while (std::getline(in, line)) : une ligne par tour, jusqu'à la fin du fichier."
  continue:
    text: "Abandonne le tour de boucle en cours et passe directement au suivant."
    example: "Une ligne vide ou un commentaire : continue, on lit la ligne d'après."
  auto:
    text: "Laisse le compilateur déduire le type à partir de la valeur. Utile quand le type est long et déjà écrit à droite du signe égal."
    example: "const auto clay = std::make_shared<r3d::Lambertian>(…) : clay est un std::shared_ptr<r3d::Lambertian>."
  try:
    text: "Ouvre un bloc dont on surveille les erreurs. Si une exception est lancée dedans, même très loin dans les appels, l'exécution saute au catch."
    example: "Tout main est dans le try : une erreur dans loadObj y remonte."
  catch:
    text: "Attrape l'exception lancée dans le try qui précède. Le type entre parenthèses dit quelles exceptions on attrape."
    example: "catch (const std::exception& error) : toute erreur de la bibliothèque standard, dont std::runtime_error."
  std::exception:
    text: "L'ancêtre de toutes les exceptions de la bibliothèque standard. L'attraper attrape aussi std::runtime_error et les autres."
    example: "catch (const std::exception& error) dans main."
  what():
    text: "Renvoie le message d'une exception, celui qu'on a donné en la construisant."
    example: "error.what() : « OBJ, ligne 18231 : index 0 hors limites »."
  std::runtime_error:
    text: "Une exception pour les erreurs qu'on ne découvre qu'à l'exécution, comme un fichier mal formé. Elle porte un message."
    example: "throw std::runtime_error(\"OBJ : impossible d'ouvrir \" + path);"
  std::to_string:
    text: "Convertit un nombre en chaîne de caractères, pour l'insérer dans un message."
    example: "std::to_string(18231) donne \"18231\"."
  std::istream:
    text: "Un flux d'entrée : n'importe quelle source de texte qu'on lit au fur et à mesure, fichier ou chaîne en mémoire. Le parser l'accepte pour ne pas dépendre de l'origine du texte."
    example: "parseObj(std::istream& in) accepte un std::ifstream comme un std::istringstream."
  std::ifstream:
    text: "Un flux d'entrée branché sur un fichier du disque. Il s'ouvre à la construction et se ferme tout seul à la fin de la fonction."
    example: "std::ifstream file(path); puis parseObj(file)."
  std::istringstream:
    text: "Un flux d'entrée branché sur une chaîne en mémoire. On le lit exactement comme un fichier, ce qui sert à découper une ligne en mots et à écrire des tests sans fichier."
    example: "std::istringstream fields(\"v 1 2 3\"); fields >> keyword; donne \"v\"."
  ">>":
    title: ">> : l'extraction"
    text: "Lit la prochaine valeur d'un flux et la range dans la variable de droite. Les espaces servent de séparateurs, et le type de la variable décide de la conversion : un mot pour une chaîne, un nombre pour un double."
    example: "fields >> v.x lit un nombre ; fields >> keyword lit un mot."
  fail():
    text: "Vrai si une lecture du flux a échoué, par exemple quand on attendait un nombre et qu'on a trouvé du texte ou plus rien."
    example: "\"v 1 2\" : la troisième lecture échoue, fields.fail() devient vrai."
  eof():
    title: "eof() : fin du flux"
    text: "Vrai si la lecture est allée jusqu'au bout du texte (end of file). Sert à vérifier qu'un champ a été converti en entier, sans reste."
    example: "\"12abc\" : la lecture s'arrête après 12, eof() reste faux, le champ est refusé."
  std::getline:
    text: "Lit une ligne entière d'un flux, sans le retour à la ligne, et renvoie faux quand il n'y a plus rien à lire."
    example: "while (std::getline(in, line)) parcourt le fichier ligne par ligne."
  is_open():
    text: "Vrai si le fichier a bien été ouvert. Faux s'il n'existe pas ou n'est pas lisible."
    example: "Un chemin mal tapé : is_open() est faux, loadObj lance une erreur."
  find:
    text: "Cherche un caractère dans une chaîne et renvoie sa position, ou std::string::npos s'il n'y est pas. Un second argument dit d'où commencer la recherche."
    example: "\"3/7/2\".find('/') vaut 1 ; find('/', 2) vaut 3."
  std::string::npos:
    text: "La valeur que renvoie find quand il ne trouve rien. C'est le plus grand std::size_t possible, jamais une vraie position."
    example: "Dans \"12\", find('/') renvoie npos : le sommet n'a que sa position."
  substr:
    text: "Découpe un morceau de chaîne : à partir d'une position, sur une longueur donnée. Sans longueur, jusqu'au bout."
    example: "\"3/7/2\".substr(0, 1) donne \"3\" ; substr(4) donne \"2\"."
  empty():
    text: "Vrai si la chaîne ou le tableau ne contient rien."
    example: "Dans \"1//7\", le champ du milieu est vide ; une ligne blanche donne un mot-clé vide."
  push_back:
    text: "Ajoute un élément à la fin d'un std::vector, qui s'agrandit tout seul."
    example: "mesh.positions.push_back(point) : le sommet suivant prend le numéro d'après."
  size():
    text: "Le nombre d'éléments d'un std::vector, en std::size_t."
    example: "mesh.positions.size() : combien de sommets on a lus jusqu'ici."
  std::make_shared:
    text: "Crée un objet et le std::shared_ptr qui le désigne, en un seul appel. Les arguments vont au constructeur de l'objet."
    example: "std::make_shared<Triangle>(pa, pb, pc, material)."
  argc:
    text: "Le nombre d'arguments de la ligne de commande, nom du programme compris."
    example: "./r3d assets/suzanne.obj : argc vaut 2."
  argv:
    text: "Les arguments de la ligne de commande, sous forme de textes. argv[0] est le nom du programme, argv[1] le premier vrai argument."
    example: "./r3d assets/suzanne.obj : argv[1] vaut \"assets/suzanne.obj\"."
  char**:
    text: "Le type de argv : un tableau de chaînes à la façon du C, chaque chaîne étant elle-même un tableau de caractères."
    example: "int main(int argc, char** argv)"
  std::cerr:
    text: "La sortie d'erreur. Elle s'affiche dans le terminal même quand la sortie normale est redirigée vers un fichier."
    example: "r3d … > suzanne.ppm : l'image va dans le fichier, le message d'erreur reste à l'écran."
  EXIT_SUCCESS:
    text: "Le code de sortie « tout s'est bien passé », c'est-à-dire 0, écrit en toutes lettres."
    example: "return EXIT_SUCCESS; à la fin du rendu."
  EXIT_FAILURE:
    text: "Le code de sortie « échec », non nul. Un script ou make sait ainsi que le programme a raté."
    example: "./r3d fichier_absent.obj && echo ok : le echo ne s'exécute pas."
  "[obj]":
    title: "[obj] : l'étiquette du test"
    text: "Une étiquette Catch2 qui range le test dans une famille. On peut lancer seulement cette famille."
    example: "./build/tests \"[obj]\" ne lance que les tests du parser."
  std::uint64_t:
    text: "Un entier sans signe sur exactement 64 bits, quelle que soit la machine. C'est le type de la graine du générateur et du nombre de rayons, qui dépasse vite les quatre milliards."
    example: "std::uint64_t seed = 42; Il faut #include <cstdint>."
  has_value:
    title: "has_value()"
    text: "Demande à un std::optional s'il contient quelque chose. C'est la question « le rayon a-t-il touché un objet ? »."
    example: "!hit.has_value() : rien touché, on renvoie la couleur du ciel."
  std::thread:
    text: "Lance une fonction sur un autre fil d'exécution, qui avance en même temps que le reste du programme et partage toute sa mémoire. Le système répartit les threads sur les cœurs."
    example: "std::thread(worker, 3) appelle worker(3) sur un nouveau thread. Détruit sans join : std::terminate arrête le programme."
  hardware_concurrency:
    title: "std::thread::hardware_concurrency()"
    text: "Le nombre de threads que la machine fait tourner vraiment en parallèle, en général le nombre de cœurs. La norme l'autorise à répondre 0 s'il ne sait pas."
    example: "10 sur un M1 Max."
  unsigned:
    title: "unsigned int"
    text: "Un entier qui ne peut pas être négatif. C'est le type que renvoie hardware_concurrency, converti ensuite en int pour le reste du code."
    example: "unsigned int n = 10;"
  std::min:
    text: "Renvoie le plus petit de deux nombres. Sert à couper la dernière bande ou la dernière tuile au bord de l'image."
    example: "std::min(30 + 32, 45) donne 45 : la tuile s'arrête au bord."
  "[&camera":
    title: "[&camera, ..., firstRow, lastRow]() { ... }"
    text: "Une lambda : une fonction sans nom écrite sur place. Entre crochets, ce qu'elle emporte de la fonction qui l'entoure : avec &, l'objet lui-même ; sans &, une copie."
    example: "firstRow est copié : chaque thread garde sa bande, même quand la boucle passe à la suivante."
  join:
    title: "join()"
    text: "Attend qu'un thread ait fini. render ne retourne qu'après avoir joint tous ses threads, donc l'image est complète."
    example: "Un std::thread détruit sans join arrête tout le programme (std::terminate)."
  std::atomic:
    text: "Un entier que plusieurs threads peuvent modifier en même temps sans course aux données : chaque opération est indivisible. C'est le distributeur de tickets des tuiles."
    example: "std::atomic<std::size_t> nextTile{0}; Il faut #include <atomic>."
  fetch_add:
    title: "fetch_add(1)"
    text: "Lit la valeur d'un std::atomic et lui ajoute 1 en une seule opération, puis renvoie l'ancienne valeur. Deux threads qui l'appellent au même instant reçoivent deux numéros différents."
    example: "Le compteur vaut 12 : un thread reçoit 12, le suivant 13."
  "[&]":
    text: "Une lambda qui emporte tout ce dont elle a besoin par référence, sans faire la liste. worker utilise sept variables de render : les nommer une à une n'apporterait rien."
    example: "Sûr ici parce que render attend la fin de chaque thread avant de détruire ses variables."
  "true":
    text: "La valeur booléenne vrai. Avec while, elle fait tourner la boucle jusqu'à ce qu'un break l'arrête."
    example: "while (true) { ... break; ... }"
  break:
    text: "Sort immédiatement de la boucle en cours."
    example: "Plus de tuile à piocher : break, le thread a fini."
  +=:
    text: "Ajoute à la variable de gauche la valeur de droite. a += b revient à a = a + b."
    example: "localRayCount += renderTile(...) cumule les rayons de chaque tuile."
  \r:
    title: "\\r : retour en début de ligne"
    text: "Ramène le curseur au début de la ligne sans en commencer une nouvelle. La ligne suivante écrase la précédente : la progression se met à jour sur place."
    example: "\"\\rTuiles : 12 / 40\" remplace \"Tuiles : 11 / 40\"."
  "[renderer]":
    text: "Une étiquette Catch2, le deuxième argument de TEST_CASE. Elle permet de ne lancer que les tests du renderer."
    example: "TEST_CASE(\"tiles cover every pixel exactly once\", \"[renderer]\")"
  std::chrono::steady_clock:
    title: "steady_clock : le chronomètre"
    text: "Une horloge garantie monotone : elle n'avance que dans un sens, même si l'heure du système est corrigée pendant le rendu. C'est celle qu'il faut pour mesurer une durée."
    example: "Avec system_clock, une resynchronisation réseau pendant le rendu peut donner une durée négative."
  time_point:
    text: "Un instant lu sur une horloge. Seul, il ne veut rien dire : c'est la différence entre deux instants qui donne une durée."
    example: "end - start donne la durée du rendu."
  now():
    text: "Lit l'horloge à cet instant précis. On l'appelle juste avant et juste après le rendu, rien d'autre entre les deux."
    example: "std::chrono::steady_clock::now()"
  std::chrono::duration:
    title: "duration : une durée qui connaît son unité"
    text: "Une durée dont le type porte l'unité. duration<double> compte des secondes dans un nombre à virgule : impossible de confondre millisecondes et secondes."
    example: "duration<double> de 1.47 : une seconde et 47 centièmes."
  count():
    text: "Sort le nombre brut d'une durée, dans son unité. C'est ce nombre qu'on divise pour obtenir des rayons par seconde."
    example: "elapsed.count() donne 1.47."
  std::atoi:
    text: "Convertit un texte en entier. Sur un texte illisible, elle renvoie 0 sans prévenir."
    example: "std::atoi(\"8\") donne 8, std::atoi(\"huit\") donne 0, soit « threads automatiques » pour --threads."
  "*scene.world":
    title: "* : déréférencer"
    text: "L'étoile devant un pointeur donne l'objet pointé. render attend l'objet lui-même, pas son adresse."
    example: "Sans l'étoile : erreur, un HittablePtr (shared_ptr<const Hittable>) n'est pas un const Hittable&."
  -DCMAKE_BUILD_TYPE=Release:
    text: "Donne une valeur à une variable CMake au moment de la configuration. Ici, compiler ce dossier de build avec les optimisations."
    example: "Sans elle, build-release serait un second build Debug."
  Release:
    text: "Le type de build optimisé : -O3 -DNDEBUG avec GCC et Clang. Le compilateur inline, vectorise, garde les valeurs en registre, et les assert disparaissent."
    example: "126,9 s en Debug, 9,37 s en Release, même code."
  /dev/null:
    text: "Un fichier spécial qui avale tout ce qu'on y écrit. On y envoie l'image quand seul le temps affiché nous intéresse."
    example: "> /dev/null : rien n'est écrit sur le disque."
  --width:
    text: "Option de notre programme : la largeur de l'image en pixels. La hauteur suit le format."
    example: "--width 200 : le banc d'essai, 200 × 112."
  --spp:
    text: "Option de notre programme : le nombre d'échantillons par pixel (samples per pixel)."
    example: "--spp 4 pour le banc d'essai, 64 par défaut."
  --threads:
    text: "Option de notre programme : le nombre de threads de rendu. 0 ou une valeur illisible : autant que de cœurs."
    example: "--threads 1 pour mesurer l'algorithme seul."
  --no-bvh:
    text: "Option de notre programme : garder la liste au lieu de l'arbre, pour mesurer ce que la BVH apporte."
    example: "9,37 s avec --no-bvh, 0,081 s sans."
  static:
    title: "static : une méthode de la classe"
    text: "La méthode appartient à la classe, pas à une boîte en particulier. On l'appelle sans objet devant, et elle a accès aux membres privés des boîtes qu'elle reçoit."
    example: "Aabb::surrounding(a, b)"
  std::max:
    text: "Le plus grand de deux nombres. Avec un NaN en second argument, il renvoie le premier : la dalle fautive est ignorée."
    example: "rayT.min = std::max(rayT.min, t0) : l'entrée la plus tardive."
  std::swap:
    text: "Échange le contenu de deux variables."
    example: "Rayon vers les x négatifs : on entre par le mur max, t0 et t1 s'inversent."
  double&:
    title: "double& : une référence modifiable"
    text: "Sans const devant, la référence permet de modifier l'original. padAxis change directement les coordonnées de la boîte."
    example: "padAxis(min_.x, max_.x) élargit la boîte sur x."
  virtual:
    text: "Marque une méthode que chaque objet concret redéfinit. L'appel passe par l'objet réel : sphère ou triangle pour une Shape, primitive, liste ou nœud de BVH pour un Hittable."
    example: "world.hit(...) appelle Primitive::hit ou BvhNode::hit selon l'objet."
  = 0:
    title: "= 0 : une méthode pure"
    text: "La méthode n'a pas de corps ici : toute classe concrète doit l'écrire. Tant qu'elle manque, la classe ne compile pas."
    example: "Ajouter boundingBox() = 0 : le compilateur liste tous les objets à compléter."
  = default:
    text: "Demande au compilateur d'écrire la version standard de la fonction."
    example: "virtual ~Hittable() = default : un destructeur virtuel qui ne fait rien de spécial."
  ~Hittable:
    text: "Le destructeur, appelé quand l'objet disparaît. Virtuel, il garantit que détruire une primitive via un Hittable détruit bien une primitive."
    example: "Sans virtual, le dernier shared_ptr libéré n'appellerait pas le bon destructeur dans certains cas."
  ~Shape:
    text: "Le destructeur de l'interface Shape. Virtuel, il garantit que détruire un triangle via un pointeur de Shape détruit bien un triangle."
    example: "virtual ~Shape() = default;"
  explicit:
    text: "Interdit au compilateur d'utiliser ce constructeur pour une conversion implicite. Un vecteur d'objets ne devient pas un BvhNode sans qu'on l'écrive."
    example: "BvhNode bvh(objects); compile, BvhNode bvh = objects; non."
  std::sort:
    text: "Trie une plage sur place. On lui donne le début, la fin, et une fonction qui dit si a passe avant b."
    example: "std::sort(objects.begin(), objects.end(), comesFirstOnX)"
  begin():
    text: "Un itérateur, un curseur posé sur le premier élément du vecteur. Avec end(), il délimite la plage à traiter."
    example: "objects.begin()"
  end():
    text: "Un curseur posé juste après le dernier élément. La plage va de begin() inclus à end() exclu."
    example: "objects.end()"
codeNotes:
  s01-cmake-core:
    notes:
      "1": "La bibliothèque qui contient tout le raytracer, sans main. L'exécutable et les tests s'appuient dessus."
      "2": "Nouveau : l'arbre de boîtes de la section 06, dans son propre dossier accel/. Ce n'est pas une forme, c'est une façon de ranger les objets de la scène."
      "5": "Nouveau : le triangle de la section 02, deuxième Shape après la sphère."
      "9": "Nouveau : le lecteur de fichiers OBJ de la section 03."
      "12": "Nouveau : la boîte englobante, la brique de base de la BVH."
      "13": "Le renderer gagne les tuiles et les threads. C'est lui qui crée les threads, d'où la dépendance plus bas."
      "17": "Les includes partent de src/, pour la bibliothèque comme pour tout ce qui en dépend."
      "18": "Les avertissements stricts, transmis à tout ce qui utilise r3d_core."
      "19": "Avec GCC et Clang, les trois niveaux d'avertissement habituels."
      "20": "L'équivalent pour le compilateur de Microsoft."
      "23": "Cherche la bibliothèque de threads du système. REQUIRED arrête la configuration si elle manque, au lieu d'échouer à l'édition de liens."
      "24": "Lie les threads à r3d_core. PUBLIC les transmet à l'exécutable et aux tests, qui appellent le renderer."
    steps:
      - lines: "1-16"
        title: "Les fichiers du cœur"
        text: "La liste des sources, rangée par dossier, avec quatre nouveaux venus : la BVH, le triangle, le parser OBJ et la boîte englobante."
      - lines: "17-21"
        title: "Ce qui ne change pas"
        text: "Les includes depuis src/ et les avertissements stricts, comme au jour 1."
      - lines: "23-24"
        title: "Les threads"
        text: "On trouve la bibliothèque de threads de la plateforme et on la lie au cœur, puisque c'est le renderer qui crée les threads."
  s01-cmake-tests:
    notes:
      "1": "Un seul exécutable regroupe tous les tests du projet."
      "6": "Déjà là au jour 2 : la Primitive et la liste d'objets."
      "8": "Nouveau : impact, ratés, face arrière et lissage du triangle."
      "9": "Nouveau : le parser OBJ."
      "10": "Nouveau : le renderer multithread doit rendre la même image qu'un seul thread."
      "11": "Nouveau : la boîte englobante."
      "12": "Nouveau : la BVH doit donner les mêmes impacts que la liste simple."
  s02-triangle-h:
    notes:
      "3": "L'interface Shape et SurfaceHit. std::optional, Ray et Interval arrivent avec elle."
      "7": "Un triangle est une Shape : la scène le teste comme une sphère, sans savoir ce qu'il est. final : rien n'en hérite."
      "9": "Premier constructeur : trois sommets, rien d'autre. Le triangle est plat, il calculera lui-même sa normale."
      "10": "Second constructeur : les mêmes sommets, plus une normale par sommet, celles que Blender exporte pour lisser."
      "17": "La seule méthode exigée par Shape : un impact géométrique, ou rien."
      "19": "const : tester un rayon ne modifie pas le triangle. override : le compilateur vérifie que la signature est bien celle de l'interface."
      "22": "Les trois sommets, dans l'ordre. Cet ordre décide de la face avant."
      "25": "Toujours trois normales, même pour un triangle plat : un seul chemin de code pour le lissage."
      "27": "Dernier champ, et pas de matériau : comme la sphère, le triangle ne répond qu'à « où ? » et « avec quelle normale ? »."
    steps:
      - lines: "1-5"
        title: "Une seule dépendance"
        text: "L'interface Shape. Pas de pointeur partagé, pas de matériau : le triangle n'en tient aucun."
      - lines: "7-15"
        title: "Deux façons de construire"
        text: "Un triangle plat, qui calcule sa normale, ou un triangle lisse, qui reçoit une normale par sommet."
      - lines: "17-19"
        title: "Le contrat"
        text: "intersect, la seule méthode qu'une Shape doit fournir. La même signature que la sphère."
      - lines: "21-28"
        title: "Ce que le triangle retient"
        text: "Trois sommets, trois normales. Rien de précalculé de plus, c'est l'atout de Möller–Trumbore, et rien qui parle de matière."
  s02-triangle-cc:
    notes:
      "3": "Pour std::fabs, la valeur absolue du déterminant."
      "7": "Ce qui suit n'existe que dans ce fichier."
      "9": "Sous ce seuil, le rayon est considéré parallèle au plan. 1e-8 est assez petit pour ne rater aucun vrai impact en double."
      "16": "Copie les sommets avant même d'entrer dans le corps du constructeur."
      "17": "La normale du plan : le produit vectoriel des deux arêtes qui partent de A, ramené à une longueur de 1. Son sens suit l'ordre des sommets."
      "18": "Un triangle plat donne sa normale à ses trois sommets. Le mélange de trois normales identiques redonnera la même."
      "29": "Le triangle lisse copie simplement ce qu'on lui donne : sommets et normales exportées."
      "30": "Rien à calculer : le corps est vide."
      "32": "Le cœur du fichier : un impact géométrique, ou rien."
      "35": "E1, l'arête de A vers B. Avec E2, elles servent de repère au dosage des sommets."
      "36": "E2, l'arête de A vers C."
      "38": "P, le premier produit vectoriel de la formule. Il resservira pour u."
      "39": "Le déterminant. Proche de zéro : le rayon longe le plan. Son signe dit de quel côté il arrive."
      "40": "Seule vérification faite tout de suite : diviser par un nombre presque nul donnerait des t absurdes."
      "43": "On divise une seule fois, puis on multiplie trois fois : une division coûte plus cher."
      "45": "T, la flèche qui va du sommet A à l'origine du rayon."
      "46": "Q, le second produit vectoriel, partagé par v et t."
      "47": "u, la dose du sommet B."
      "48": "v, la dose du sommet C."
      "49": "t, la distance le long du rayon. Dans cette version simple, on calcule tout avant de décider."
      "51": "Le point est dans le triangle si les trois doses sont positives : u, v, et w = 1 - u - v."
      "53": "Dehors, ou hors de l'intervalle accepté : raté. surrounds écarte aussi l'acné, les impacts à t presque nul."
      "57": "Le compte rendu de l'impact, rempli champ par champ. Un SurfaceHit, comme la sphère : le matériau sera ajouté par la Primitive."
      "59": "Le point touché, retrouvé en avançant de t sur le rayon."
      "63": "La normale du plan, dans le sens donné par l'ordre des sommets."
      "65": "Le rayon et la normale se tournent le dos : on arrive par la face avant. On décide avec la normale géométrique, jamais la lissée."
      "68": "w, la dose du sommet A : ce qui reste quand on a dosé B et C."
      "69": "Le mélange des trois normales de sommets, avec les mêmes doses que le point d'impact."
      "71": "Renormalisé : une moyenne de flèches unitaires est en général plus courte que 1."
      "72": "La normale stockée doit toujours faire face au rayon. Par la face avant, on la garde."
      "75": "Par la face arrière, on la retourne. Le verre a besoin de savoir qu'il est à l'intérieur."
      "77": "Un impact, rangé dans le std::optional."
    steps:
      - lines: "1-11"
        title: "Préparer le fichier"
        text: "La valeur absolue, et le seuil sous lequel un rayon est considéré parallèle."
      - lines: "13-30"
        title: "Deux constructeurs"
        text: "Le triangle plat calcule sa normale par produit vectoriel et la donne à ses trois sommets. Le triangle lisse garde celles qu'on lui donne."
      - lines: "32-43"
        title: "Le rayon touche-t-il le plan ?"
        text: "Les deux arêtes, le premier produit vectoriel, le déterminant. Presque nul : le rayon est parallèle, on s'arrête là."
      - lines: "45-55"
        title: "Est-il dans le triangle ?"
        text: "Les doses u et v, la distance t, puis une seule décision : trois doses positives et une distance acceptée."
      - lines: "57-66"
        title: "Remplir l'impact"
        text: "Distance, point, et le côté, décidé avec la normale géométrique. Aucun matériau : ce n'est pas le métier d'une forme."
      - lines: "68-77"
        title: "Lisser"
        text: "Les trois normales de sommets mélangées avec les doses du point, renormalisées, puis tournées vers le rayon."
  s02-triangle-early:
    notes:
      "2": "u est calculé seul, avant Q : c'est la première condition qu'on peut vérifier."
      "3": "Dose de B négative ou supérieure à 1 : raté, sans payer le produit vectoriel de Q. C'est le cas le plus fréquent."
      "7": "Q n'est calculé que pour les rayons qui ont passé le test de u."
      "9": "Dose de C négative, ou w = 1 - u - v négatif : le point est hors du triangle."
      "13": "t n'est calculé que si le point est dans le triangle."
      "14": "Dernière condition : l'impact doit tomber dans l'intervalle accepté. Mêmes conditions qu'avant, seul l'ordre change."
    steps:
      - lines: "1-5"
        title: "Tester u tout de suite"
        text: "La plupart des rayons ratent ici, avant le second produit vectoriel."
      - lines: "7-11"
        title: "Puis v"
        text: "Q et v ne sont calculés que pour les rayons encore en lice."
      - lines: "13-16"
        title: "Enfin t"
        text: "La distance ne sert que si le point est dans le triangle."
  s02-triangle-test:
    notes:
      "4": "Pour l'infini, borne lointaine de l'intervalle."
      "5": "intersect renvoie un std::optional : impact ou rien."
      "16": "Une distance plus grande que toutes les autres : aucun impact n'est trop loin."
      "18": "Tout ce qui est devant le rayon, sauf ce qui colle à son origine. Le même intervalle que le rendu."
      "19": "Le triangle de référence, à plat dans le plan z = 0. A, B, C tournent dans le sens antihoraire vu d'en haut : la face avant regarde +z."
      "21": "Trois sommets, rien d'autre : pas de matériau à fournir, seule la géométrie est testée."
      "22": "Tous les rayons tombent à la verticale, vers le bas. Les valeurs attendues se lisent sur un dessin."
      "28": "Un rayon qui part de z = 2 au-dessus du point (0.25, 0.25), bien à l'intérieur."
      "30": "intersect, la méthode de Shape : on interroge la forme seule, sans scène ni matériau."
      "31": "Il doit toucher. S'il rate, le test s'arrête ici au lieu de lire un impact absent."
      "32": "Parti de z = 2, il touche z = 0 après deux unités : t vaut 2."
      "33": "Il arrive d'en haut, du côté où pointe la normale : face avant."
      "34": "Triangle plat, face avant : la normale stockée est +z."
      "38": "(0.8, 0.8) : u + v = 1.6, au-delà de l'arête BC."
      "39": "x = -0.1 : dose de B négative, à gauche de l'arête AC."
      "40": "Un optional vide vaut faux : REQUIRE_FALSE vérifie que le rayon rate."
      "46": "Un rayon horizontal, à hauteur z = 1 : il ne traversera jamais le plan z = 0."
      "47": "Déterminant nul : raté, sans division par zéro."
      "51": "Le même point, mais par en dessous, en montant."
      "54": "Les deux faces se touchent : pas de backface culling."
      "55": "Arrivé par derrière : frontFace est faux."
      "56": "La normale est retournée pour faire face au rayon : -z."
      "60": "Un triangle lisse avec des normales choisies pour que le mélange soit facile à prévoir."
      "63": "Normale de A : +z."
      "64": "Normale de B : +x."
      "66": "Le milieu de l'arête AB : moitié A, moitié B, rien de C."
      "71": "Moitié +z, moitié +x, renormalisé : 1/√2 sur x."
      "72": "Et 1/√2 sur z. Sans renormalisation, on lirait 0.5."
    steps:
      - lines: "1-12"
        title: "Ce dont le test a besoin"
        text: "Catch2, l'infini, std::optional et le triangle, plus quelques noms importés pour alléger."
      - lines: "14-24"
        title: "Un décor commun"
        text: "Un triangle à plat dans z = 0, sans matériau, un intervalle qui accepte tout ce qui est devant, une direction verticale."
      - lines: "26-35"
        title: "Toucher par devant"
        text: "Un rayon vertical au milieu du triangle : t = 2, face avant, normale +z."
      - lines: "37-48"
        title: "Deux façons de rater"
        text: "Hors des arêtes, et parallèle au plan."
      - lines: "50-57"
        title: "Toucher par derrière"
        text: "La face arrière est touchée, et sa normale est retournée vers le rayon."
      - lines: "59-73"
        title: "Le lissage"
        text: "Au milieu de AB, la normale est à mi-chemin entre celles de A et de B, renormalisée."
  s03-obj-sample:
    notes:
      "1": "Un commentaire occupe toute la ligne. Le parser saute toute ligne dont le premier mot commence par #."
      "2": "Premier sommet de la liste, donc le numéro 1. Aucune ligne ne porte ce numéro : on le compte en lisant."
      "5": "Quatrième position. Les quatre coins du carré, chacun écrit une seule fois."
      "6": "Une normale, dans sa propre liste. Elle porte le numéro 1 de la liste vn, indépendamment des v."
      "7": "Une coordonnée de texture. Le parser la saute pour l'instant, mais elle compte dans la numérotation des vt."
      "9": "Une face ne contient aucune coordonnée, seulement des numéros de sommets. Quatre numéros : un quad, que l'éventail coupera en deux triangles."
      "11": "Chaque sommet de face au format complet : position, texture, normale. Trois listes, trois numéros."
  s03-obj-h:
    notes:
      "3": "Le parser lit un flux d'entrée, pas un nom de fichier. C'est ce qui permet de le nourrir avec une chaîne dans les tests."
      "4": "Pour std::shared_ptr : makeTriangles rend des objets partagés, comme le reste de la scène."
      "8": "La seule dépendance au projet hors de math : l'interface Shape. Le parser ne voit ni les matériaux ni la scène."
      "9": "Les positions et les normales sont des Vec3."
      "13": "Un sommet de face : deux numéros, l'un dans la liste des positions, l'autre dans celle des normales."
      "14": "-1 veut dire « absent ». Une face écrite f 1 2 3 n'a jamais de normale, son champ reste à -1."
      "15": "Pas de champ pour la texture : le parser ignore vt, il n'a rien à retenir."
      "18": "Un triangle du fichier : trois sommets, chacun réduit à ses deux numéros. Aucune coordonnée ici."
      "24": "Le maillage tel que le fichier le décrit : deux listes de valeurs et une liste de triangles qui pointent dedans."
      "25": "Les positions, dans l'ordre des lignes v. Le numéro OBJ 1 est ici la case 0."
      "26": "Les normales, dans leur propre liste, numérotées à part."
      "27": "Les triangles, déjà découpés en éventail et déjà en base 0."
      "30": "Lit du texte OBJ depuis n'importe quelle source. Ne connaît ni les fichiers ni la géométrie."
      "31": "Ouvre un fichier sur le disque et le confie à parseObj. Le seul étage qui touche au système de fichiers."
      "33": "Transforme les numéros en vrais triangles. Le seul étage qui connaît la classe Triangle, mais il les rend sous leur interface, Shape."
      "34": "Aucun matériau en paramètre : habiller les triangles, c'est le travail de celui qui assemble la scène."
    steps:
      - lines: "1-11"
        title: "Ce dont le header a besoin"
        text: "Des flux pour lire, des tableaux pour ranger, des pointeurs partagés pour rendre la géométrie, et les types du projet."
      - lines: "13-22"
        title: "Un sommet, un triangle"
        text: "Un sommet de face n'est qu'une paire de numéros. Un triangle, trois de ces paires."
      - lines: "24-28"
        title: "Le maillage indexé"
        text: "Deux listes de valeurs et une liste de triangles qui les citent par numéro : la structure même du fichier OBJ."
      - lines: "30-34"
        title: "Trois étages"
        text: "Ouvrir un fichier, lire le texte, construire les formes, sans matériau. Chaque fonction ne fait qu'une de ces choses."
  s03-obj-cc:
    notes:
      "3": "Pour std::size_t, le type des tailles de tableau."
      "4": "Pour ouvrir un fichier en lecture, dans loadObj."
      "5": "Pour std::istringstream, qui découpe une ligne en mots et convertit un champ en nombre."
      "6": "Pour std::runtime_error, l'exception lancée quand le fichier est mal formé."
      "8": "makeTriangles construit des Triangle : seul ce fichier a besoin de connaître la classe."
      "12": "Les quatre aides qui suivent restent privées à ce fichier. Le header n'en montre rien."
      "14": "Fabrique l'erreur sans la lancer. Chaque appelant écrit throw lui-même : on voit à chaque endroit que la fonction s'arrête là."
      "16": "Le message commence toujours par le numéro de ligne. Sur un fichier de 40 000 lignes, c'est la seule information utile."
      "21": "Convertit un champ de texte, comme \"12\", en entier."
      "22": "Un flux sur ce seul champ : la conversion se fait avec >>, comme pour n'importe quelle lecture."
      "24": "Lit autant de chiffres que possible et s'arrête au premier caractère qui n'en est pas un."
      "25": "Deux conditions : la lecture a réussi, et elle est allée jusqu'au bout. \"12abc\" lit 12, mais laisse un reste."
      "27": "Un champ lu à moitié est une erreur. Accepter 12 pour \"12abc\" masquerait un fichier corrompu."
      "34": "Transforme un numéro OBJ en case de tableau, ou refuse s'il ne désigne rien."
      "35": "La taille de la liste au moment où la face est lue, pas sa taille finale."
      "37": "Le numéro brut, tel qu'il est écrit : positif, négatif, ou zéro."
      "38": "La taille est convertie en int pour être comparée et additionnée à un index qui peut être négatif."
      "43": "Un numéro positif compte depuis le début, à partir de 1."
      "44": "On retire 1 ici, une fois pour toutes. Le reste du programme ne verra que des cases qui commencent à 0."
      "46": "Un numéro négatif compte depuis le dernier élément lu : -1 avec trois sommets lus donne 3 - 1 = 2, le troisième."
      "49": "Zéro n'existe pas en OBJ. Une case négative ou au-delà de la liste désigne un sommet absent, ou pas encore lu."
      "52": "On s'arrête sur la première erreur, avec la ligne fautive, plutôt que de rendre un maillage faux."
      "57": "Lit un sommet de face, dans l'une des quatre formes : 3, 3/7, 3/7/2 ou 3//2."
      "61": "Où est le premier / ? Sa position découpe le mot en champs."
      "62": "Pas de / du tout : le mot entier est la position, forme f 1 2 3."
      "64": "On passe la taille actuelle de la liste des positions, pour vérifier le numéro contre ce qui a été lu."
      "68": "Tout ce qui précède le premier / est la position, quelle que soit la forme."
      "73": "On cherche un second /, après le premier."
      "75": "Un seul / : forme 3/7, position et texture. La texture est ignorée, il n'y a pas de normale."
      "78": "Tout ce qui suit le second / est la normale."
      "80": "Le cas 3/7/ ne laisse rien après le second / : le champ vide veut dire « absent », pas une erreur."
      "81": "La normale est vérifiée contre sa propre liste, celle des vn, numérotée à part."
      "87": "Lit les trois nombres qui suivent v ou vn sur la même ligne."
      "89": "Trois lectures successives : x, y, z, séparés par des espaces."
      "92": "Il suffit de tester une fois à la fin : après une lecture ratée, toutes les suivantes échouent aussi."
      "101": "Le cœur du parser. Il ne sait pas si le texte vient d'un fichier ou d'une chaîne."
      "104": "Le compteur de lignes, pour que chaque erreur dise où elle est."
      "106": "Une ligne par tour, jusqu'à la fin du texte."
      "107": "Le compteur avance avant tout traitement : la première ligne porte le numéro 1, comme dans un éditeur."
      "108": "Un flux sur cette seule ligne, pour la découper en mots."
      "110": "Le premier mot de la ligne : le mot-clé qui dit quoi faire du reste."
      "112": "Une ligne vide ne donne aucun mot. Une ligne qui commence par # est un commentaire. Dans les deux cas, on passe."
      "116": "Une position : trois nombres, ajoutés au bout de la liste. Son numéro est sa place dans la liste."
      "119": "Une normale, rangée dans sa propre liste."
      "122": "Une face : on lit d'abord tous ses sommets, puis on découpe."
      "125": "Lit les mots restants un par un, autant qu'il y en a : trois pour un triangle, quatre pour un quad, plus pour un n-gon."
      "130": "Moins de trois sommets ne forme aucune surface. Le fichier est faux, on le dit."
      "136": "L'éventail. i part de 1 et s'arrête à l'avant-dernier : n sommets donnent n - 2 triangles."
      "137": "Toujours le sommet 0 comme pivot, puis deux voisins consécutifs : (v0, vi, vi+1)."
      "143": "Tout autre mot-clé (vt, mtllib, usemtl, s, o, g) n'a eu aucune branche : sa ligne a été sautée sans erreur. Le maillage rendu ne contient que des positions, des normales et des triangles."
      "146": "Le seul étage qui touche au disque. Il ouvre, vérifie, puis délègue tout à parseObj."
      "147": "Ouvre le fichier en lecture. Il se refermera tout seul à la fin de la fonction."
      "148": "Un chemin faux doit le dire tout de suite, au lieu de rendre un maillage vide sans un mot."
      "155": "Passe des numéros aux vrais triangles. C'est ici seulement que le parser rencontre la géométrie."
      "159": "Un tour par triangle du fichier."
      "160": "Les numéros deviennent des positions. Ils ont été vérifiés par le parser, l'accès ne peut pas sortir de la liste."
      "164": "Les normales de sommet ne servent que si les trois sommets en ont une. Une seule manquante, et on n'en utilise aucune."
      "167": "Normalisée de nouveau : un fichier écrit à la main ou par script ne garantit pas des normales de longueur 1."
      "173": "Triangle à normales lissées : la normale est interpolée entre les trois sommets."
      "176": "Pas de normales : le triangle utilise sa normale géométrique, la même sur toute sa surface."
    steps:
      - lines: "1-12"
        title: "Les outils de lecture"
        text: "Fichiers, flux sur chaîne, exceptions, et un espace privé pour les aides que personne d'autre n'a besoin de voir."
      - lines: "14-32"
        title: "Une erreur qui dit où, un nombre lu en entier"
        text: "parseError construit le message avec le numéro de ligne. parseInteger refuse tout champ qu'il ne lit pas jusqu'au bout."
      - lines: "34-55"
        title: "De la base 1 à la base 0"
        text: "Un numéro positif perd 1, un négatif compte depuis la fin de ce qui a été lu. Tout numéro qui ne désigne rien est refusé."
      - lines: "57-97"
        title: "Découper les champs"
        text: "Un sommet de face est coupé à ses / pour trouver la position et, s'il y en a une, la normale. readVec3 lit les trois nombres d'un v ou d'un vn."
      - lines: "101-153"
        title: "Lire ligne par ligne"
        text: "Chaque ligne donne un mot-clé qui l'aiguille. Les faces sont découpées en éventail. loadObj ne fait qu'ouvrir le fichier et passer la main."
      - lines: "155-181"
        title: "Des numéros aux triangles"
        text: "Chaque triangle indexé va chercher ses positions, ses normales s'il en a trois, et devient un Triangle, rendu comme une simple Shape."
  s03-obj-test:
    notes:
      "1": "Les macros de base de Catch2 : TEST_CASE et REQUIRE."
      "3": "Pour std::istringstream : chaque test donne au parser une chaîne au lieu d'un fichier."
      "4": "Pour std::runtime_error, l'erreur attendue dans le dernier test."
      "11": "Tous les tests portent l'étiquette [obj], pour les lancer seuls."
      "12": "Le fichier OBJ du test, écrit en dur. Aucun fichier sur le disque, aucun mock."
      "13": "Un commentaire en tête : il doit être sauté sans compter comme une ligne utile."
      "17": "La face cite les sommets 1, 2 et 3, numérotés comme dans le fichier."
      "18": "Le même parseObj que celui du rendu, nourri par une chaîne."
      "20": "Trois lignes v, trois positions. Le commentaire n'a rien ajouté."
      "22": "Le sommet 1 du fichier est la case 0 : la conversion en base 0 a eu lieu."
      "23": "Le troisième sommet, 3 dans le fichier, est la case 2."
      "24": "Pas de normale dans f 1 2 3 : le champ garde sa valeur d'absence."
      "30": "Un carré, quatre sommets, une face de quatre numéros."
      "33": "Quatre sommets donnent 4 - 2 = 2 triangles."
      "34": "Le second triangle de l'éventail est (1, 3, 4) dans le fichier, (0, 2, 3) en base 0. Le pivot reste le premier sommet."
      "42": "Trois positions, puis une texture et une normale : chaque forme de sommet a de quoi pointer quelque part."
      "45": "Forme position seule."
      "46": "Forme position / texture : pas de normale."
      "47": "Forme complète : la normale est le troisième champ."
      "48": "Le cas qui casse les parsers trop optimistes : le champ texture est vide."
      "51": "Quatre faces de trois sommets, quatre triangles. Aucune forme n'a fait planter le parser."
      "52": "Forme 1/1 : la normale reste absente, la texture est ignorée."
      "53": "Forme 1/1/1 : la normale 1 du fichier devient la case 0."
      "54": "Forme 1//1 : même résultat, malgré le champ vide au milieu."
      "61": "La face utilise -3, -2, -1, puis un quatrième sommet arrive après. Il ne doit pas changer le sens des négatifs."
      "64": "-3 avec trois sommets lus désigne le premier, case 0. Pas le deuxième, comme si on comptait sur les quatre sommets du fichier."
      "65": "-1 désigne le dernier sommet lu au moment de la face, case 2."
      "70": "Matériaux, nom d'objet, groupe de lissage : des mots-clés que le parser ne connaît pas."
      "73": "Ils sont sautés sans erreur, et le seul triangle est bien lu."
      "78": "Une face qui cite le sommet 0, qui n'existe pas en OBJ."
      "79": "Le parser doit refuser, avec une std::runtime_error, plutôt que de lire la case -1."
      "83": "Une face qui cite le sommet 4 alors que trois seulement ont été lus."
      "84": "Même refus : un numéro au-delà de la liste ne désigne rien."
    steps:
      - lines: "1-6"
        title: "Préparer les tests"
        text: "Catch2, les flux sur chaîne pour simuler un fichier, et le parser."
      - lines: "8-25"
        title: "La base 1"
        text: "Un triangle simple, précédé d'un commentaire. Les numéros 1, 2, 3 doivent devenir 0, 1, 2."
      - lines: "27-37"
        title: "L'éventail"
        text: "Un quad donne deux triangles, et le second part toujours du premier sommet."
      - lines: "39-55"
        title: "Les quatre formes"
        text: "Position seule, avec texture, complète, et sans texture avec un champ vide. Seules les deux dernières ont une normale."
      - lines: "57-66"
        title: "Les index négatifs"
        text: "Ils comptent depuis ce qui a été lu au moment de la face, pas depuis la fin du fichier."
      - lines: "68-86"
        title: "Ignorer et refuser"
        text: "Les mots-clés inconnus passent en silence. Un numéro qui ne désigne rien arrête la lecture avec une erreur."
  s03-main:
    notes:
      "1": "Pour EXIT_SUCCESS et EXIT_FAILURE, les codes de sortie écrits en toutes lettres."
      "2": "Pour std::exception, la famille de toutes les erreurs qu'on attrape à la fin."
      "3": "std::cout pour l'image, std::cerr pour le message d'erreur."
      "6": "Pour std::move, qui passe les pointeurs à la Primitive sans les recopier."
      "12": "Le nouveau module : lire un fichier OBJ et en faire des triangles."
      "17": "La Primitive du jour 2 : l'enveloppe qui associe une forme et un matériau."
      "21": "Un helper local : une forme et un matériau entrent, un objet de scène sort. Le même rôle que ball au jour 2, mais pour n'importe quelle Shape."
      "22": "Les deux pointeurs sont pris par valeur : place en reçoit sa propre copie, qu'elle peut ensuite céder."
      "25": "std::move cède ces copies à la Primitive, au lieu d'en fabriquer une de plus."
      "30": "main reçoit maintenant la ligne de commande : argc compte les arguments, argv les contient."
      "31": "Tout le programme est surveillé. Une erreur lancée n'importe où, même au fond du parser, remonte jusqu'ici."
      "32": "Le modèle léger par défaut : lancer le programme sans argument rend toujours quelque chose."
      "33": "argv[0] est le nom du programme. S'il y a un argument de plus, c'est le chemin du modèle."
      "38": "Un seul matériau, terre cuite mate, partagé par tous les triangles du modèle."
      "40": "Ouvre et lit le fichier. Si le chemin est faux ou le contenu mal formé, l'exception saute directement au catch."
      "42": "Les numéros deviennent des formes nues : makeTriangles ne prend pas de matériau."
      "45": "Chaque triangle est habillé de terre cuite par place, puis ajouté à la scène comme n'importe quel autre objet."
      "50": "Le sol passe aussi par place : une sphère immense, assez grande pour paraître plate sous le modèle."
      "51": "Centre 1000,98 sous l'origine et rayon 1000 : le sommet de la sphère affleure à y = -0,98, juste sous le menton de Suzanne."
      "54": "Un champ de vision serré, pour que le modèle remplisse le cadre."
      "55": "Un peu au-dessus et en recul, face au modèle."
      "56": "Visée légèrement sous le centre, pour garder le sol dans l'image."
      "59": "Le path tracing du jour 2, dix rebonds au plus. La profondeur est un réglage de l'intégrateur, pas du rendu."
      "62": "16 échantillons par pixel : assez pour juger le lissage des normales, assez peu pour un rendu rapide."
      "64": "Le même appel qu'au jour 2. Le renderer ne sait pas que le monde est fait de triangles, ni comment la lumière est calculée."
      "66": "L'image part sur la sortie standard, redirigée vers un fichier au lancement."
      "67": "Tout s'est bien passé : code de sortie 0."
      "68": "Attrape toute erreur de la bibliothèque standard, dont la std::runtime_error du parser."
      "69": "Le message sur la sortie d'erreur, qui reste à l'écran même quand l'image est redirigée. Il contient le numéro de ligne fautif."
      "70": "Code d'échec : un script qui enchaîne les rendus voit que celui-ci a raté, au lieu d'un plantage brutal sans message."
    steps:
      - lines: "1-17"
        title: "Les modules de la scène"
        text: "Bibliothèque standard pour les erreurs, la sortie et std::move, puis un module du projet par étage : caméra, géométrie, intégrateur, lecture OBJ, image, matériaux, rendu, scène."
      - lines: "19-28"
        title: "Habiller une forme"
        text: "place associe une forme et un matériau dans une Primitive. C'est la seule couture entre les triangles du parser et la scène."
      - lines: "30-35"
        title: "Le chemin du modèle"
        text: "Un modèle par défaut, remplacé par le premier argument s'il y en a un."
      - lines: "37-51"
        title: "Construire la scène"
        text: "Le modèle chargé, converti en formes, chacune habillée de terre cuite, puis un sol gris sous lui."
      - lines: "53-66"
        title: "Cadrer et rendre"
        text: "La caméra face au modèle, un intégrateur, des réglages légers, puis l'image écrite sur la sortie standard."
      - lines: "67-71"
        title: "Réussir ou dire pourquoi"
        text: "Code 0 si tout va bien. Sinon, le message de l'erreur et un code d'échec."
  s04-renderer-bands-h:
    notes:
      "3": "Pour std::uint64_t, le type de la graine : un entier de taille fixe, le même sur toutes les machines."
      "7": "L'interface Integrator du jour 2 : le renderer ne connaît qu'elle, jamais un intégrateur précis."
      "12": "Tous les réglages du rendu dans une seule structure : render garde la même signature quand on en ajoute un."
      "14": "Le seul nouveau réglage. 0 veut dire « autant que de threads matériels », on ne fixe pas un nombre de cœurs dans le code."
      "15": "La graine de départ. Chaque ligne en dérivera la sienne, ce qui rend l'image reproductible."
      "18": "La signature ne change pas : main.cc continue d'appeler render sans savoir qu'il y a des threads derrière."
      "20": "L'intégrateur est prêté en const& : tous les threads le partagent, en lecture seule."
    steps:
      - lines: "1-8"
        title: "Les inclusions"
        text: "Le type entier de la graine, et les pièces que le rendu relie : la caméra, l'image, l'intégrateur, le monde."
      - lines: "12-16"
        title: "Les réglages"
        text: "Un seul ajout depuis le jour 2 : le nombre de threads, à 0 pour laisser la machine décider."
      - lines: "18-21"
        title: "Le rendu"
        text: "La même fonction qu'au jour 2. Les threads restent un détail interne."
  s04-renderer-bands-cc:
    notes:
      "3": "Pour std::min, qui coupe la dernière bande au bord de l'image."
      "4": "Nouveau : de quoi lancer des threads et connaître le nombre de cœurs."
      "5": "Pour ranger les threads lancés, afin de tous les attendre à la fin."
      "13": "La boucle de rendu du jour 2, réduite à une bande de lignes. C'est le travail d'un seul thread."
      "15": "L'intégrateur partagé : radiance est const, dix threads peuvent l'appeler en même temps sans se gêner."
      "19": "L'image est prêtée sans const : le thread y écrit. Mais seulement ses propres lignes, d'où l'absence de course."
      "21": "On divise une fois, puis on multiplie à chaque pixel."
      "23": "De firstRow à lastRow exclu : la bande de ce thread, et rien d'autre."
      "26": "Un générateur neuf par ligne, de graine seed + j. La ligne j tire toujours les mêmes nombres, quel que soit le thread qui la rend."
      "30": "Plusieurs rayons au hasard dans le pixel, l'antialiasing du jour 2."
      "31": "La caméra est partagée par tous les threads. sampleRay est const : elle ne change rien en répondant."
      "32": "La lumière est calculée ailleurs. Le renderer passe le générateur de la ligne, jamais un générateur commun."
      "35": "Chaque pixel n'est écrit qu'ici, et une seule ligne appartient à un seul thread : jamais deux écritures au même endroit."
      "40": "Transforme le réglage threadCount en un nombre réel de threads."
      "41": "Un nombre demandé explicitement est respecté tel quel."
      "44": "Sinon, on demande au système combien de threads la machine fait tourner en parallèle."
      "46": "La norme autorise la réponse 0 quand l'information manque. On se replie sur un thread plutôt que d'en lancer zéro."
      "49": "La réponse est un entier sans signe ; le reste du code travaille en int."
      "54": "Même signature qu'au jour 2 : rien ne change pour l'appelant."
      "58": "L'image est allouée une fois, avant les threads, et ne sera plus redimensionnée : ses cases ne bougent pas pendant que les threads écrivent dedans."
      "63": "Une division arrondie au supérieur. 225 lignes pour 10 threads : 23 par bande, et la dernière n'en a que 18. Arrondi vers le bas, il resterait des lignes que personne ne rend."
      "66": "On garde chaque thread lancé : il faudra tous les attendre."
      "67": "Une bande par thread."
      "68": "Le début de la bande."
      "70": "La fin, coupée au bord de l'image pour la dernière bande, plus courte."
      "71": "Le thread démarre dès sa création et rend sa bande pendant que la boucle lance les suivants."
      "72": "La caméra, le monde, l'intégrateur, les réglages et l'image sont pris par référence : les mêmes objets pour tous les threads, sans copie."
      "73": "Les bornes sont copiées : chaque thread garde sa bande, même quand la boucle passe à la suivante et change firstRow."
      "74": "Le thread ne fait qu'une chose : rendre ses lignes."
      "80": "On attend chaque thread, dans l'ordre. Le dernier à finir fixe la durée du rendu."
      "81": "join bloque jusqu'à la fin du thread. Sans lui, render rendrait l'image pendant que des threads y écrivent encore, et détruirait des variables qu'ils lisent."
      "83": "Tous les threads ont fini : l'image est complète."
    steps:
      - lines: "1-7"
        title: "Ce qui arrive"
        text: "Deux en-têtes de plus : les threads, et un tableau pour les garder. Ni ciel ni matériau : la lumière reste l'affaire de l'intégrateur."
      - lines: "13-38"
        title: "Rendre une bande"
        text: "La boucle de rendu du jour 2, limitée à quelques lignes, avec un générateur neuf par ligne. C'est tout le travail d'un thread."
      - lines: "40-50"
        title: "Combien de threads"
        text: "Le réglage s'il est donné, sinon le nombre de cœurs, et un seul thread si le système ne sait pas répondre."
      - lines: "54-64"
        title: "Préparer le partage"
        text: "L'image est allouée avant tout, puis on calcule la hauteur d'une bande, arrondie pour que personne n'oublie les dernières lignes."
      - lines: "66-84"
        title: "Lancer, puis attendre"
        text: "Un thread par bande, qui démarre aussitôt. Ensuite, on attend chacun d'eux avant de rendre l'image."
  s04-integrator-h:
    notes:
      "3": "Pour std::uint64_t, le type du compteur."
      "12": "Les statistiques d'un tracé, rangées dans une structure. Un compteur de plus un jour ? Un champ de plus ici, et aucune signature à retoucher."
      "13": "Le nombre de rayons lancés, rebonds compris. 64 bits, parce qu'on dépasse vite quatre milliards."
      "16": "L'interface du jour 2, inchangée sauf sur un point."
      "19": "Toujours virtuelle pure : chaque intégrateur doit fournir sa version."
      "22": "Le nouveau paramètre, prêté sans const : l'intégrateur l'incrémente. Toutes les implémentations doivent suivre."
    steps:
      - lines: "1-8"
        title: "Les inclusions"
        text: "Un en-tête de plus, pour l'entier de taille fixe du compteur."
      - lines: "12-14"
        title: "Ce qu'on mesure"
        text: "Une petite structure de statistiques, qui ne contient pour l'instant que le nombre de rayons."
      - lines: "16-23"
        title: "L'interface élargie"
        text: "radiance prend un quatrième paramètre. C'est la seule ligne qui change, et elle oblige chaque intégrateur à changer aussi."
  s04-path-h:
    notes:
      "7": "Toujours final : rien n'hérite de PathIntegrator."
      "11": "La méthode de l'interface, avec la nouvelle signature."
      "14": "override vérifie que la signature est exactement celle d'Integrator. Sans ce nouveau paramètre, la compilation échouerait."
      "17": "trace est privée, mais c'est elle qui lance les rayons : elle a besoin du compteur aussi."
      "21": "Le même compteur, passé de rebond en rebond."
      "23": "La profondeur maximale, fixée à la construction. Lue seulement, donc partageable entre threads."
    steps:
      - lines: "7-14"
        title: "L'implémentation de l'interface"
        text: "Le constructeur ne change pas. radiance reprend la signature élargie d'Integrator."
      - lines: "16-23"
        title: "La partie privée"
        text: "trace gagne le même paramètre, puisque c'est elle qui voit chaque rebond."
  s04-path-cc:
    notes:
      "13": "Le point d'entrée appelé par le renderer, une fois par échantillon."
      "17": "radiance ne fait que transmettre : le compteur part avec le premier rayon."
      "20": "Appelée une fois par rayon, rebonds compris. C'est le seul endroit qui les voit tous."
      "25": "Trop de rebonds : on arrête et on renvoie du noir."
      "28": "Un rayon de plus. Après le test de profondeur : un rayon qui n'est pas lancé n'est pas compté."
      "34": "La question posée à la scène partagée, en lecture seule."
      "37": "Rien touché : le ciel."
      "41": "Le matériau tire au hasard avec le générateur de la tuile."
      "43": "Le matériau a absorbé le rayon."
      "46": "Le rayon rebondi repart avec le même compteur : tous les rebonds sont comptés."
      "47": "Chaque surface filtre la lumière qui lui arrive."
    steps:
      - lines: "13-18"
        title: "L'entrée"
        text: "radiance transmet le compteur à trace, sans rien compter elle-même."
      - lines: "20-28"
        title: "Compter un rayon"
        text: "Le test de profondeur, puis une incrémentation : chaque appel de trace qui va jusqu'à la scène est un rayon lancé."
      - lines: "30-47"
        title: "Le reste, inchangé"
        text: "La même logique qu'au jour 2. Seul l'appel récursif emporte le compteur avec lui."
  s04-normals-cc:
    notes:
      "12": "Le générateur reste sans nom : cet intégrateur ne tire rien au hasard."
      "13": "Le compteur, même s'il n'y aura jamais qu'un rayon par appel : la signature est imposée par l'interface."
      "14": "Un seul rayon, aucun rebond : on compte un."
      "18": "Le reste ne change pas : un impact, et sa normale convertie en couleur."
    steps:
      - lines: "10-14"
        title: "La signature imposée"
        text: "Même quatrième paramètre que PathIntegrator, et un seul rayon à compter."
      - lines: "15-23"
        title: "Inchangé"
        text: "L'intersection et la couleur de la normale, comme au jour 2."
  s04-renderer-tiles-h:
    notes:
      "4": "Pour le std::vector de tuiles que renvoie makeTiles."
      "16": "La taille d'une tuile, en pixels de côté. 32 donne assez de tuiles pour bien répartir le travail, et assez de pixels par tuile pour que piocher reste rare."
      "20": "Ce que renvoie désormais render : l'image, plus une mesure."
      "22": "Le nombre total de rayons lancés, additionné depuis les TraceStats de chaque tuile."
      "25": "Une tuile, c'est un rectangle de pixels : un coin de départ inclus, un coin de fin exclu."
      "26": "Le coin haut gauche, compris dans la tuile."
      "28": "Le coin bas droit, exclu. Une tuile va de x0 à x1 - 1 : la largeur se lit x1 - x0."
      "32": "Découpe l'image en tuiles. Publique uniquement pour pouvoir la tester seule, sans lancer de rendu."
      "36": "La signature change : un RenderResult au lieu d'une Image. main.cc devra suivre."
    steps:
      - lines: "1-9"
        title: "Les inclusions"
        text: "Un en-tête de plus, pour le tableau de tuiles."
      - lines: "13-18"
        title: "Les réglages"
        text: "Un réglage de plus : la taille des tuiles."
      - lines: "20-30"
        title: "Deux nouveaux types"
        text: "Le résultat du rendu, qui ajoute le nombre de rayons à l'image, et la tuile, un simple rectangle de pixels."
      - lines: "32-39"
        title: "Deux fonctions publiques"
        text: "Le découpage, exposé pour être testé, et le rendu, qui renvoie maintenant un résultat."
  s04-renderer-tiles-cc:
    notes:
      "4": "Pour le distributeur de tuiles et le compteur de tuiles finies, partagés par tous les threads."
      "5": "Pour std::size_t, le type des indices de tuile."
      "6": "Pour std::clog : la progression revient."
      "15": "Rend une tuile et renvoie le nombre de rayons qu'elle a coûté. Elle remplace renderRows : le morceau n'est plus une bande, c'est un rectangle."
      "20": "L'image partagée, prêtée en écriture. La fonction n'écrit que dans les pixels de sa tuile."
      "21": "Le générateur est créé par l'appelant, avec une graine tirée de l'index de la tuile."
      "22": "Les statistiques de cette tuile, à zéro. Elles vivent sur la pile du thread : aucun autre n'y touche."
      "26": "Les lignes de la tuile, de y0 à y1 exclu."
      "27": "Les colonnes de la tuile, de x0 à x1 exclu."
      "29": "Plusieurs rayons au hasard dans le pixel."
      "30": "La caméra partagée répond sans changer."
      "31": "L'intégrateur reçoit les statistiques de la tuile et y ajoute chaque rayon qu'il lance, rebonds compris."
      "34": "Le seul endroit où l'on écrit dans l'image. Les tuiles ne se chevauchent pas, donc ce pixel n'a qu'un seul thread pour l'écrire."
      "37": "Le coût de la tuile en rayons, que le thread cumule."
      "40": "Inchangé depuis l'étape 1 : le réglage, ou le nombre de cœurs, ou un seul thread."
      "54": "Découpe l'image en tuiles carrées, de gauche à droite et de haut en bas."
      "57": "Toutes les tuiles sont préparées avant le rendu. Les threads n'auront qu'à piocher un numéro."
      "58": "Une rangée de tuiles tous les tileSize pixels de hauteur."
      "59": "Une tuile tous les tileSize pixels de largeur, dans la rangée."
      "61": "Le coin haut gauche de la tuile."
      "63": "Le bord droit, coupé à la largeur de l'image : les tuiles de la dernière colonne sont plus étroites."
      "64": "Pareil en bas : la dernière rangée est moins haute si la hauteur n'est pas un multiple de tileSize."
      "65": "La tuile rejoint la liste. Son index dans la liste sera son numéro de ticket, et sa graine."
      "71": "Même entrée, nouvelle sortie : l'image et le nombre de rayons."
      "75": "L'image est allouée avant les threads, avec un compteur à zéro. Les threads écriront directement dedans."
      "77": "La liste des tuiles, calculée une fois. Elle ne bouge plus : les threads la lisent sans risque."
      "80": "Combien de threads, comme à l'étape 1."
      "83": "Le distributeur de tickets : le numéro de la prochaine tuile à rendre. Atomique, parce que tous les threads le lisent et l'avancent."
      "84": "Le nombre de tuiles finies, pour la progression. Tous les threads l'incrémentent, donc atomique aussi."
      "85": "Une case par thread, toutes à zéro. Chaque thread y déposera son total à la fin : aucune case n'est partagée."
      "87": "Ce que fait chaque thread, écrit une fois. Elle emporte toutes les variables de render par référence ; sûr, car render attend chaque thread avant de les détruire."
      "88": "Le compteur de rayons de ce thread, local : aucun autre thread n'y touche, aucune synchronisation."
      "89": "Le thread pioche jusqu'à ce qu'il n'y ait plus rien à piocher. C'est la boucle du pseudo-code."
      "91": "Prendre un ticket : lire le numéro et l'avancer d'un seul geste indivisible. Deux threads ne reçoivent jamais le même."
      "92": "Le ticket dépasse la dernière tuile : tout est distribué."
      "93": "Le thread s'arrête. Les autres finissent leur dernière tuile."
      "97": "La graine vient du numéro de la tuile, pas du thread. La tuile 7 tire les mêmes nombres quel que soit le thread qui la pioche : l'image ne dépend pas du nombre de threads."
      "98": "Rendre la tuile, et ajouter ses rayons au total du thread."
      "103": "Une tuile finie de plus. fetch_add renvoie l'ancienne valeur, d'où le + 1."
      "106": "Seul le thread 0 affiche la progression. Dix threads qui écrivent dans la console en même temps mélangeraient leurs lignes."
      "107": "Le retour en début de ligne réécrit la même ligne à chaque fois, au lieu d'en empiler des centaines."
      "111": "Le total du thread, déposé une seule fois dans sa propre case. Pas de compteur partagé pendant le rendu."
      "114": "On garde chaque thread pour l'attendre."
      "115": "Un thread par cœur, numérotés à partir de 0."
      "117": "Le thread appelle worker avec son numéro, reçu par copie. Il démarre aussitôt et commence à piocher."
      "119": "On attend tous les threads. Quand le dernier a fini, toutes les tuiles sont rendues."
      "122": "La ligne finale, écrite une fois les threads arrêtés : plus aucun risque de mélange."
      "125": "On additionne les totaux des threads, maintenant qu'ils ne bougent plus."
      "128": "L'image complète et le nombre exact de rayons."
    steps:
      - lines: "1-9"
        title: "Ce qui arrive"
        text: "Les atomiques, le type des indices, et la console, pour la progression qui revient."
      - lines: "15-38"
        title: "Rendre une tuile"
        text: "La boucle de rendu, limitée à un rectangle de pixels. Un TraceStats par tuile, prêté à l'intégrateur, donne le nombre de rayons qu'elle a coûté."
      - lines: "40-50"
        title: "Combien de threads"
        text: "Inchangé depuis la version en bandes."
      - lines: "54-69"
        title: "Découper l'image"
        text: "Des tuiles carrées, de gauche à droite et de haut en bas. Celles du bord droit et du bas sont coupées à la taille de l'image."
      - lines: "71-112"
        title: "Préparer, puis piocher"
        text: "L'image, les tuiles, le distributeur et une case de compteur par thread. Puis la boucle de chaque thread : un ticket, un test de fin, une tuile."
      - lines: "114-128"
        title: "Lancer, attendre, additionner"
        text: "Un thread par cœur, qu'on attend tous. Ensuite seulement, on additionne les compteurs."
  s04-main-call:
    notes:
      "1": "render renvoie maintenant l'image et le nombre de rayons, rangés dans un seul résultat."
      "2": "Les mêmes arguments qu'avant : la caméra, le monde, l'intégrateur, les réglages."
      "3": "On écrit l'image du résultat. Le nombre de rayons servira à la section suivante."
  s04-renderer-test:
    notes:
      "3": "Pour std::make_shared, qui crée la forme, le matériau et la primitive de la scène de test."
      "6": "Un vrai intégrateur : le test doit faire rebondir des rayons et tirer des nombres au hasard."
      "8": "Le fichier testé : makeTiles et render."
      "12": "Premier test : le découpage. Si une tuile manque ou se chevauche, des pixels sont oubliés ou rendus deux fois."
      "14": "70 n'est pas un multiple de 32 : la dernière colonne de tuiles fait 6 pixels de large. Le test vise exprès le cas du bord."
      "15": "45 non plus : la dernière rangée fait 13 pixels de haut."
      "17": "Tuiles de 32 : 3 colonnes et 2 rangées, dont plusieurs incomplètes."
      "20": "Aucune tuile ne doit dépasser le bord droit de l'image."
      "21": "Ni le bord du bas."
      "22": "On additionne l'aire de chaque tuile."
      "24": "Si l'aire totale égale celle de l'image et qu'aucune tuile ne déborde, chaque pixel est couvert une fois. Égal sans tolérance : ce sont des entiers."
      "27": "Second test : la promesse de déterminisme. Le nombre de threads ne doit rien changer à l'image."
      "30": "Une scène minimale : une sphère grise. Il suffit que des rayons rebondissent et tirent au hasard."
      "33": "La forme seule, sans matériau, comme partout depuis le jour 2."
      "35": "La primitive associe la forme et le matériau avant d'entrer dans la liste."
      "38": "Une petite image, 64 pixels de large : le test reste rapide."
      "41": "Dix rebonds au plus, comme dans main."
      "44": "Quelques échantillons par pixel, pour que le générateur soit sollicité."
      "45": "Des tuiles de 16 : plusieurs tuiles par thread, donc un ordre de pioche qui change d'une exécution à l'autre."
      "47": "Un seul thread : toutes les tuiles rendues dans l'ordre."
      "50": "Quatre threads, qui piochent les tuiles dans un ordre imprévisible."
      "54": "Même nombre de rayons au total : chaque tuile a lancé exactement les mêmes."
      "55": "On compare chaque pixel des deux images."
      "59": "== et non WithinAbs : on attend une égalité au bit près, puisque chaque tuile a tiré la même suite de nombres."
    steps:
      - lines: "1-10"
        title: "Ce dont le test a besoin"
        text: "Catch2, de quoi construire une petite scène, un intégrateur, et le renderer."
      - lines: "12-25"
        title: "Chaque pixel couvert une fois"
        text: "Une image dont les côtés ne sont pas des multiples de 32 : aucune tuile ne déborde, et leurs aires additionnées donnent celle de l'image."
      - lines: "27-45"
        title: "Une scène et des réglages"
        text: "Une sphère grise posée par une primitive, une petite caméra, un PathIntegrator, quelques échantillons et des tuiles de 16 pixels."
      - lines: "47-52"
        title: "Deux rendus"
        text: "La même scène rendue avec un thread, puis avec quatre."
      - lines: "54-64"
        title: "Identiques au bit près"
        text: "Même nombre de rayons et mêmes pixels, comparés avec == : le nombre de threads ne change rien."
  s05-main-cc:
    notes:
      "1": "Le chronomètre du C++. C'est la seule nouveauté de ce fichier côté mesure."
      "3": "Pour std::atoi, qui lit les nombres de la ligne de commande, et pour EXIT_SUCCESS et EXIT_FAILURE."
      "4": "La famille commune des erreurs, pour tout rattraper en un seul endroit à la fin de main."
      "8": "Pour std::move, dans place : la primitive prend possession de la forme et du matériau."
      "13": "L'intégrateur de path tracing : c'est lui qui fixe le nombre de rebonds."
      "14": "Le parser OBJ de la section 03 : il charge Suzanne."
      "18": "La liste reste le conteneur de la scène à cette étape. La section 06 la remplacera par un arbre."
      "19": "Primitive, pour associer chaque forme à son matériau."
      "21": "Options, LoadedScene et les fonctions d'aide ne servent qu'à ce fichier : elles n'en sortent pas."
      "23": "Tout ce qu'on peut changer sans recompiler, avec une valeur par défaut pour chaque champ."
      "24": "Le modèle chargé si on ne donne aucun chemin."
      "27": "0 veut dire « autant de threads que de cœurs ». C'est le renderer de la section 04 qui fait ce choix."
      "30": "Ce que buildScene renvoie : le monde à rendre, et le nombre de triangles pour l'affichage. Pas Scene : ce nom est réservé au futur type du dossier scene/."
      "31": "Le monde est un HittablePtr, un Hittable quelconque, pas une liste. Quand ce sera un arbre, main ne changera pas."
      "35": "Lit les arguments un par un. Pas de bibliothèque : une boucle et des comparaisons suffisent."
      "37": "On commence à 1 : argv[0] est le nom du programme lui-même."
      "38": "Copier l'argument dans une std::string permet de le comparer avec == à un texte écrit entre guillemets."
      "39": "Une option comme --spp attend une valeur juste après. Si c'est le dernier argument, il n'y en a pas."
      "40": "Le nombre de threads, pour comparer un cœur et dix sans recompiler."
      "41": "Une valeur illisible donne 0, donc « automatique » : un défaut acceptable pour un outil de mesure."
      "42": "On saute la valeur qu'on vient de lire, pour ne pas la prendre pour un chemin de modèle."
      "43": "Le nombre d'échantillons par pixel : le premier levier sur le temps de rendu."
      "46": "La largeur de l'image. Le banc d'essai tourne à 200 pixels."
      "50": "Tout ce qui n'est pas une option connue est le chemin du modèle à charger."
      "56": "Le helper de la section 03 : une forme et un matériau, posés ensemble dans une Primitive."
      "63": "Construit toute la scène à partir des options : les matériaux, le modèle, le sol et deux sphères."
      "64": "La terre cuite de Suzanne."
      "68": "Le verre, indice 1.5 : la sphère de gauche ajoute de la réfraction au benchmark."
      "69": "Le métal presque poli de la sphère de droite. Avec lui, le benchmark contient les trois matériaux."
      "72": "Lit le fichier OBJ : sommets, normales, faces."
      "74": "makeTriangles ne renvoie que des formes : io ne connaît pas les matériaux."
      "75": "Chaque triangle reçoit la terre cuite ici, dans main."
      "77": "Compté avant d'ajouter les sphères : c'est le nombre de triangles qu'on affichera."
      "79": "Le sol : une sphère immense dont le sommet affleure sous Suzanne. La forme d'abord, le matériau ensuite."
      "81": "La sphère de verre, à gauche."
      "83": "La sphère de métal, à droite."
      "86": "La liste qui recevra tous les objets. À cette étape, c'est encore elle qu'on renvoie."
      "88": "On verse les objets un par un dans la liste."
      "90": "La liste est rangée dans LoadedScene sous la forme d'un Hittable quelconque."
      "95": "argc et argv : le nombre d'arguments et leur texte. Avant, main n'en prenait aucun."
      "96": "Une erreur pendant le chargement ou le rendu atterrit dans le catch du bas, au lieu de faire planter le programme."
      "97": "Les options d'abord : tout le reste en dépend."
      "100": "Le cadrage de la caméra. Seule la largeur vient des options : la scène et le cadrage restent figés pour que les mesures se comparent."
      "102": "Un angle serré pour que Suzanne remplisse l'image."
      "107": "Dix rebonds au plus : assez pour le verre, borné pour que le temps reste prévisible. Un réglage de l'intégrateur, pas du renderer."
      "109": "Les réglages du rendu : échantillons et threads."
      "112": "Le nombre de threads passe tel quel au renderer."
      "114": "Le chronomètre démarre juste avant le rendu. Charger le modèle n'a rien à voir avec la vitesse du raytracer."
      "115": "steady_clock, pas system_clock : elle ne recule jamais, même si l'heure du système est corrigée pendant le rendu."
      "117": "L'étoile donne l'objet pointé par world : render attend la scène elle-même, pas son adresse."
      "118": "Et il s'arrête juste après. L'écriture du fichier PPM reste hors chronomètre."
      "121": "La différence de deux instants est une durée. Rangée en secondes, dans un double."
      "123": "Le nombre de secondes, sans unité, prêt pour la division."
      "124": "Le compteur de rayons, additionné depuis les TraceStats que l'intégrateur a remplis."
      "125": "Le compteur est un entier. On le convertit en double pour que la division garde ses décimales."
      "126": "Rayons par seconde, en millions : le chiffre qu'on compare d'une version à l'autre."
      "128": "Les statistiques vont dans std::clog, jamais dans std::cout : sinon elles finiraient dans l'image."
      "129": "Le temps et le débit, sur une ligne."
      "132": "L'image part sur la sortie standard, comme les jours précédents."
      "133": "Code de sortie 0 : tout s'est bien passé."
      "134": "Toute erreur de la bibliothèque standard arrive ici : fichier introuvable, ligne OBJ invalide, scène vide."
      "135": "Le message de l'erreur, sur la sortie d'erreur."
      "136": "Un code de sortie non nul : un script ou la CI savent que le rendu a échoué."
    steps:
      - lines: "1-33"
        title: "Ce dont le programme a besoin"
        text: "Le chronomètre, la conversion de texte en nombre, la géométrie, l'intégrateur et le parser OBJ. Puis deux petites structures : les options de la ligne de commande et la scène chargée."
      - lines: "35-54"
        title: "Lire la ligne de commande"
        text: "Une boucle sur les arguments. Chaque option connue lit la valeur qui la suit, tout le reste est le chemin du modèle."
      - lines: "56-91"
        title: "Construire la scène"
        text: "Quatre matériaux, Suzanne chargée depuis son fichier OBJ, un sol et deux sphères, chaque forme posée avec son matériau par place. Le tout dans une liste, renvoyée comme un Hittable quelconque."
      - lines: "95-112"
        title: "Préparer caméra, intégrateur et rendu"
        text: "Le cadrage reste figé, seule la largeur de l'image vient des options. Les rebonds se règlent sur l'intégrateur, les échantillons et les threads sur le rendu."
      - lines: "114-130"
        title: "Chronométrer le rendu seul"
        text: "Deux lectures d'horloge autour de render, et rien d'autre. La durée et le compteur de rayons donnent le débit, affiché hors de l'image."
      - lines: "132-137"
        title: "Écrire l'image ou l'erreur"
        text: "L'image sur la sortie standard et un code de succès. En cas d'erreur, un message et un code d'échec."
  s05-release:
    notes:
      "1": "Un second dossier de build, configuré en Release. Le dossier build/ reste en Debug pour les tests et le débogueur."
      "2": "Compile la version optimisée dans son propre dossier. Les deux builds coexistent."
      "3": "Le banc d'essai : 200 pixels de large, 4 échantillons, un seul thread. L'image part dans /dev/null, seul le temps affiché compte."
  s06-axis-value:
    notes:
      "1": "Lit la composante x, y ou z d'un vecteur à partir d'un numéro d'axe. Le slab test et le tri de la BVH bouclent sur les axes avec elle."
      "2": "Axe 0 : x. La convention vaut pour tout le fichier aabb et pour la BVH."
      "8": "Axe 2, ou tout autre numéro : z. Pas d'erreur possible, l'appelant ne passe que 0, 1 ou 2."
  s06-aabb-h:
    notes:
      "3": "L'intervalle de t du rayon : le slab test le rétrécit axe par axe."
      "9": "Une boîte alignée sur les axes : deux coins, aucune rotation. C'est ce qui rend son test si rapide."
      "11": "La boîte vide, qui ne contient rien. Elle sert de point de départ pour englober des objets un par un."
      "12": "Une boîte à partir de deux coins, donnés dans n'importe quel ordre."
      "14": "La plus petite boîte qui contient deux boîtes. Elle n'appartient à aucune boîte en particulier, d'où static."
      "16": "Le coin des plus petits x, y, z."
      "17": "Le coin des plus grands x, y, z."
      "18": "Le centre de la boîte, à mi-chemin des deux coins. La BVH trie les objets selon ce point."
      "19": "L'axe sur lequel la boîte est la plus étalée : c'est là que la BVH coupe."
      "21": "Le rayon traverse-t-il la boîte pendant l'intervalle rayT ? Oui ou non, sans calculer de point d'impact."
      "24": "Les deux coins sont privés : seul le constructeur les fixe, et il garantit que min est bien sous max."
    steps:
      - lines: "1-7"
        title: "Ce dont la boîte a besoin"
        text: "L'intervalle de t, le rayon et les vecteurs."
      - lines: "9-14"
        title: "Fabriquer des boîtes"
        text: "Une boîte vide, une boîte à partir de deux coins, et une boîte qui en englobe deux autres."
      - lines: "16-21"
        title: "Ce qu'une boîte sait dire"
        text: "Ses coins, son centre, son axe le plus long, et si un rayon la traverse."
      - lines: "23-28"
        title: "Deux coins, et rien d'autre"
        text: "Toute la boîte tient dans deux points privés."
  s06-aabb-cc:
    notes:
      "3": "Pour std::min, std::max et std::swap."
      "4": "Pour l'infini, qui sert à fabriquer la boîte vide."
      "9": "L'épaississement des boîtes plates est un détail interne de ce fichier."
      "11": "L'épaisseur minimale d'une boîte : un dix-millième d'unité, invisible à l'échelle de la scène."
      "13": "Reçoit les deux bornes d'un axe par référence : elle élargit directement la boîte, sans rien renvoyer."
      "14": "Une boîte plate sur cet axe, comme celle d'un triangle couché sur le sol."
      "15": "On écarte les deux murs de la moitié de l'épaisseur minimale, de chaque côté."
      "22": "La boîte vide."
      "25": "L'infini existe en nombre à virgule. Il rend la boîte vide neutre sans aucun cas particulier."
      "27": "min tout en haut, à +∞. N'importe quel objet ajouté aura un min plus petit."
      "28": "max tout en bas, à −∞. Une boîte retournée : elle ne contient rien."
      "31": "Une boîte à partir de deux points, donnés dans n'importe quel ordre."
      "32": "Le coin min prend le plus petit des deux sur chaque axe."
      "35": "Le coin max prend le plus grand."
      "38": "Puis chaque axe reçoit une épaisseur minimale. C'est ici qu'un triangle plat obtient une boîte testable."
      "43": "La boîte qui en englobe deux autres : le plus petit coin min, le plus grand coin max."
      "44": "On part d'une boîte vide qu'on écrase aussitôt. Membre de la classe, la fonction a accès aux coins privés de box, a et b."
      "45": "Sur chaque axe, le plus petit des deux min."
      "48": "Et le plus grand des deux max."
      "54": "L'axe où la boîte est la plus étalée, celui que la BVH coupe."
      "55": "La taille de la boîte sur chaque axe : un coin moins l'autre."
      "56": "x l'emporte s'il est strictement plus grand que les deux autres."
      "59": "Sinon, le duel se joue entre y et z."
      "62": "En cas d'égalité, z gagne. Ça n'a pas d'importance : n'importe quel axe donne un arbre correct."
      "65": "Le slab test. rayT est une copie : on peut la rétrécir librement, l'appelant ne voit rien."
      "66": "Une paire de murs à la fois : x, puis y, puis z."
      "67": "La position de départ du rayon sur cet axe."
      "68": "On divise une fois, puis on multiplie deux fois. Une composante nulle donne ±∞, et le test reste juste."
      "71": "Le mur du bas de la dalle."
      "72": "Le mur du haut."
      "73": "L'instant où le rayon croise le mur du bas."
      "74": "L'instant où il croise le mur du haut."
      "75": "Un rayon qui va vers les valeurs négatives croise d'abord le mur du haut."
      "76": "On échange : t0 reste l'entrée dans la dalle, t1 la sortie."
      "79": "L'entrée dans la boîte, c'est la plus tardive des entrées dans les dalles."
      "80": "La sortie, c'est la plus précoce des sorties."
      "81": "Le rayon ressort d'une dalle avant d'être entré dans une autre : les fenêtres ne se recouvrent pas."
      "82": "Raté. Inutile de regarder les axes suivants."
      "85": "Les trois dalles se recouvrent pendant un moment : le rayon traverse la boîte."
    steps:
      - lines: "1-20"
        title: "L'épaisseur minimale"
        text: "Une fonction interne élargit un axe trop fin, pour que le slab test reste fiable sur les boîtes plates."
      - lines: "22-29"
        title: "La boîte vide"
        text: "min à +∞, max à −∞ : une boîte retournée, qui ne change rien à celle qu'on lui ajoute."
      - lines: "31-41"
        title: "Une boîte à partir de deux coins"
        text: "On range les coordonnées dans le bon ordre, puis on épaissit les axes plats."
      - lines: "43-52"
        title: "Englober deux boîtes"
        text: "Le plus petit des min et le plus grand des max, axe par axe."
      - lines: "54-63"
        title: "L'axe le plus long"
        text: "On compare les trois tailles de la boîte et on renvoie le numéro de la plus grande."
      - lines: "65-86"
        title: "Le slab test"
        text: "Pour chaque paire de murs, les instants d'entrée et de sortie. La fenêtre du rayon se rétrécit à chaque axe ; si elle se ferme, la boîte est ratée."
  s06-aabb-test:
    notes:
      "13": "La portée infinie : aucun impact connu ne limite encore le rayon."
      "15": "La fenêtre de t habituelle : un peu après l'origine, jusqu'à l'infini."
      "16": "Un cube de côté 2 centré sur l'origine. Toutes les distances se calculent de tête."
      "17": "Un rayon qui descend l'axe z, vers le cube."
      "22": "Part de z = 5 et descend droit sur le centre du cube."
      "23": "Il entre à t = 4 et sort à t = 6 : touché."
      "27": "Décalé à x = 3, il passe à côté du cube, qui s'arrête à x = 1."
      "32": "Même point de départ, mais il s'éloigne : le cube est derrière lui."
      "33": "Les instants de traversée sont négatifs, hors de la fenêtre : rejeté."
      "38": "Le rayon s'arrête à t = 3, le cube commence à t = 4. Le cas d'un objet plus loin qu'un impact déjà trouvé."
      "43": "Direction nulle en x et en y, mais l'origine est entre les murs x : la division par zéro donne ±∞, et ça doit marcher."
      "44": "Même direction, mais x = 1.5 est hors des murs : jamais dans la dalle x."
      "50": "Deux coins à la même hauteur : une boîte d'épaisseur nulle, comme celle d'un sol."
      "52": "Le constructeur a dû l'épaissir."
      "53": "Et un rayon qui tombe dessus la touche."
      "57": "Hauteur 5, largeur 1, profondeur 2 : l'axe le plus long est y."
      "58": "Une boîte réduite à un segment le long de z."
      "60": "Fusionnée avec le cube : de −1 à 9 en z, de −1 à 1 ailleurs. Teste surrounding au passage."
      "61": "y est l'axe 1."
      "62": "z est l'axe 2."
    steps:
      - lines: "1-19"
        title: "Un cube de référence"
        text: "Un cube centré sur l'origine, une fenêtre de t standard et une direction : de quoi calculer tous les résultats attendus de tête."
      - lines: "21-34"
        title: "Touché, à côté, derrière"
        text: "Les trois cas de base du slab test."
      - lines: "36-40"
        title: "Plus loin que la limite"
        text: "Un rayon raccourci ne doit pas toucher une boîte située au-delà de sa portée."
      - lines: "42-54"
        title: "Les cas numériques"
        text: "Une composante de direction nulle, et une boîte plate qui doit avoir été épaissie."
      - lines: "56-63"
        title: "L'axe le plus long"
        text: "Deux boîtes dont on connaît l'axe le plus étalé, dont une obtenue par fusion."
  s06-shape-h:
    notes:
      "1": "La forme doit connaître le type Aabb pour le renvoyer : shape.h inclut la boîte, qui vit plus bas, dans math/."
      "3": "SurfaceHit ne bouge pas : la boîte ne change rien à ce qu'un impact décrit."
      "5": "L'interface de toutes les formes pures : sphère, triangle, et celles qui viendront."
      "8": "Inchangée : où le rayon touche-t-il la forme ?"
      "11": "La nouveauté : chaque forme doit dire quelle boîte l'englobe. Pure, elle force chaque forme concrète à répondre, sinon rien ne compile."
    steps:
      - lines: "1-3"
        title: "Un include de plus"
        text: "La boîte entre dans le fichier ; le reste de l'en-tête ne change pas."
      - lines: "5-12"
        title: "Une question de plus pour les formes"
        text: "En plus de l'intersection, chaque forme sait donner sa boîte englobante."
  s06-sphere-h:
    notes:
      "1": "La sphère renvoie sa boîte, calculée une fois pour toutes dans le constructeur."
      "3": "Les membres privés : centre, rayon, et maintenant la boîte."
      "6": "La boîte stockée avec la sphère. La renvoyer coûte une copie de six nombres."
  s06-sphere-cc:
    notes:
      "2": "Les membres sont remplis avant le corps du constructeur."
      "3": "Un rayon négatif est ramené à zéro. Sans ça, la boîte ci-dessous serait retournée."
      "6": "Le rayon sur chaque axe : la demi-diagonale du cube qui enferme la sphère."
      "7": "Du centre moins le rayon au centre plus le rayon : le plus petit cube qui contient la sphère."
  s06-triangle-h:
    notes:
      "1": "Même réponse que la sphère : la boîte calculée à la construction, renvoyée par copie."
      "3": "Les trois sommets et leurs trois normales, comme avant."
      "10": "Le nouveau membre, rempli par les deux constructeurs."
  s06-triangle-cc:
    notes:
      "1": "Fin du premier constructeur. Une boîte pour deux sommets, une boîte réduite au troisième, et la boîte qui englobe les deux : la plus petite qui contient tout le triangle."
      "4": "Le second constructeur, celui des normales lissées venues du fichier OBJ."
      "11": "Son corps était vide, {} : il s'ouvre pour accueillir la boîte."
      "12": "La même ligne : deux constructeurs, une seule façon de calculer la boîte."
    steps:
      - lines: "1-2"
        title: "Le premier constructeur"
        text: "La boîte est calculée en dernier, une fois les sommets rangés."
      - lines: "4-13"
        title: "Le second constructeur"
        text: "Même calcul. Le corps, vide jusqu'ici, reçoit la ligne de la boîte."
  s06-hittable-h:
    notes:
      "1": "L'interface de tout ce que la scène contient : primitive, liste, et bientôt nœud de BVH."
      "3": "Détruire un objet à travers un Hittable appelle le bon destructeur, celui de la primitive ou de la liste."
      "4": "Inchangée : le rayon touche-t-il l'objet, et avec quel matériau ?"
      "7": "La même question que Shape, posée un étage plus haut. C'est celle-ci que la BVH posera, puisqu'elle range des Hittable."
      "10": "L'alias du jour 2 : la BVH s'en servira pour ses enfants, exactement comme la liste."
  s06-primitive-h:
    notes:
      "1": "L'intersection, inchangée : la forme calcule, la primitive ajoute le matériau."
      "4": "La primitive doit répondre, puisqu'elle est un Hittable. Mais elle n'a aucune géométrie à elle."
      "5": "Elle délègue à sa forme. Le matériau ne change pas la place qu'un objet occupe."
  s06-hittable-list-h:
    notes:
      "1": "La liste renvoie une boîte tenue à jour à chaque ajout."
      "4": "Les objets de la liste, des HittablePtr comme avant."
      "5": "La boîte de toute la liste. Construite vide par défaut : elle ne contient rien tant que rien n'est ajouté."
  s06-hittable-list-cc:
    notes:
      "1": "Ajouter un objet à la liste."
      "2": "La boîte de la liste grossit pour englober le nouvel objet. Partie d'une boîte vide, elle n'a pas de cas particulier pour le premier."
      "3": "Puis l'objet rejoint la liste, comme avant : on prend possession du pointeur avec std::move."
  s06-bvh-h:
    notes:
      "3": "Les enfants du nœud sont des pointeurs partagés."
      "6": "Le nœud range des Hittable : il dépend de scene/, et scene/ ne sait pas qu'il existe."
      "10": "Un nœud de BVH se comporte comme n'importe quel objet de la scène. On peut le mettre partout où on attend un Hittable."
      "12": "Construit tout l'arbre à partir d'une liste d'objets. explicit empêche un vecteur de devenir un nœud sans qu'on l'écrive."
      "13": "Le vecteur est reçu par valeur : le nœud a sa propre copie, qu'il peut trier sans toucher à celle de l'appelant."
      "15": "Le parcours de l'arbre : tester la boîte, puis les enfants."
      "18": "La boîte du nœud englobe celles de tous ses descendants."
      "21": "L'enfant gauche : un autre nœud, ou directement une primitive."
      "22": "L'enfant droit. Une feuille à un seul objet le met des deux côtés."
      "23": "Calculée une fois, à la construction."
    steps:
      - lines: "1-8"
        title: "Ce dont le nœud a besoin"
        text: "Des pointeurs partagés, des vecteurs, et l'interface Hittable de scene/."
      - lines: "10-18"
        title: "Un objet de la scène comme un autre"
        text: "Un constructeur qui bâtit l'arbre, et les deux réponses que tout Hittable doit savoir donner."
      - lines: "20-24"
        title: "Deux enfants et une boîte"
        text: "Un nœud ne stocke rien d'autre."
  s06-bvh-cc:
    notes:
      "1": "Le nœud vit dans accel/ : une façon de ranger les objets de la scène, pas une forme."
      "3": "Pour std::sort."
      "5": "Pour std::invalid_argument, lancée sur une liste vide."
      "11": "La position du centre d'un objet sur un axe : la clé du tri."
      "13": "On prend le centre de la boîte de l'objet, pas l'objet lui-même : ainsi sphères et triangles se trient de la même façon."
      "16": "Dit si a passe avant b quand on range les objets de gauche à droite."
      "18": "Plus petit centre en x d'abord."
      "21": "La même chose de bas en haut."
      "26": "Et d'arrière en avant."
      "31": "Trie la liste selon l'axe demandé."
      "32": "Par référence : le tri se fait sur place, dans la copie du nœud."
      "34": "Une fonction de comparaison par axe : trois branches simples plutôt qu'une lambda qui capture l'axe."
      "36": "Toute la plage, du premier au dernier objet, rangée selon les centres en x."
      "48": "Le constructeur bâtit tout l'arbre, récursivement."
      "49": "Une copie de la liste : chaque nœud trie la sienne sans gêner son parent."
      "50": "Un nœud sans objet n'a pas de boîte et rien à tester."
      "51": "On refuse tout de suite, avec un message clair, plutôt qu'un arbre bancal."
      "55": "Étape 1 : la boîte qui englobe tous les objets du nœud."
      "56": "Grossie objet par objet, en partant de la boîte vide du constructeur par défaut."
      "59": "Un seul objet : une feuille."
      "61": "Il est placé des deux côtés. Testé deux fois, mais hit n'a aucun cas particulier à gérer."
      "64": "Deux objets : une feuille aussi, un de chaque côté."
      "70": "Sinon, on trie selon l'axe le plus long de la boîte, là où les objets sont le plus étalés."
      "74": "On coupe à la médiane, par nombre d'objets : chaque moitié rétrécit, même si tous les centres sont identiques."
      "75": "La moitié gauche, avant la médiane."
      "76": "La moitié droite, à partir de la médiane."
      "77": "On répartit la liste triée : les premiers à gauche, les autres à droite."
      "85": "Chaque moitié devient un nouveau nœud, qui recommence le même travail. La récursion s'arrête aux feuilles."
      "86": "Pareil à droite. Les deux enfants ont le même nombre d'objets, à un près : l'arbre est équilibré."
      "89": "Le parcours : un rayon descend l'arbre."
      "91": "Le rayon rate la boîte du nœud : il rate tout ce qu'elle contient."
      "92": "Tout le sous-arbre est écarté sans un seul test de plus."
      "95": "On interroge d'abord l'enfant gauche, sur tout l'intervalle du rayon."
      "98": "L'enfant droit cherchera jusqu'à la même limite..."
      "99": "...sauf si le gauche a trouvé un impact."
      "100": "Alors le droit ne cherche que plus près que lui. Une boîte qui commence plus loin est rejetée sans regarder dedans."
      "103": "L'intervalle qui rétrécit du jour 2, appliqué aux boîtes."
      "105": "Un impact à droite est forcément plus proche que celui de gauche, grâce à la limite."
      "108": "Sinon, celui de gauche, ou rien si aucun des deux n'a touché."
    steps:
      - lines: "1-29"
        title: "Comparer deux objets sur un axe"
        text: "La clé du tri est le centre de la boîte de chaque objet. Une fonction par axe dit lequel passe avant l'autre."
      - lines: "31-44"
        title: "Trier selon un axe"
        text: "Choisit la bonne fonction de comparaison et trie la liste sur place."
      - lines: "48-68"
        title: "La boîte du nœud, et les feuilles"
        text: "Refuser une liste vide, englober tous les objets, et s'arrêter s'il en reste un ou deux."
      - lines: "70-87"
        title: "Couper en deux et recommencer"
        text: "Trier selon l'axe le plus long, couper à la médiane, et confier chaque moitié à un nouveau nœud."
      - lines: "89-109"
        title: "Descendre l'arbre"
        text: "Rater la boîte écarte toute la branche. Sinon, l'enfant gauche, puis le droit avec une limite raccourcie, et on garde l'impact le plus proche."
  s06-bvh-test:
    notes:
      "2": "Pour WithinAbs : comparer deux distances à virgule avec une tolérance."
      "9": "La BVH, depuis son nouveau dossier."
      "11": "Le matériau gris dont chaque primitive a besoin."
      "12": "Le générateur aléatoire du projet, à graine fixe : le test tire toujours les mêmes sphères et les mêmes rayons."
      "13": "La liste, qui sert de référence."
      "14": "La primitive, qui associe chaque sphère à son matériau."
      "20": "Un seul matériau, partagé par toutes les sphères. Le test ne le regarde jamais, mais une primitive en exige un."
      "23": "Une sphère enveloppée dans une primitive : ce que la scène range vraiment."
      "26": "La forme pure, sans matériau."
      "27": "La primitive l'associe au gris. Pas de nullptr : la règle du jour 2 tient aussi dans les tests."
      "35": "Graine 11 : un test reproductible, qui échoue toujours de la même façon s'il échoue."
      "36": "Les objets passés à la BVH."
      "37": "Les mêmes objets dans une liste : la référence, celle qui teste tout."
      "38": "200 sphères éparpillées dans un cube de 20 de côté."
      "42": "Des rayons variés, pour que les boîtes se chevauchent."
      "44": "Une primitive par sphère, créée une seule fois."
      "45": "La même primitive va dans le vecteur..."
      "46": "...et dans la liste."
      "48": "L'arbre est construit à partir du vecteur."
      "52": "2 000 rayons, dans toutes les directions."
      "54": "Partis du centre de la scène, au milieu des sphères."
      "55": "La réponse de la liste, qui teste chaque sphère : c'est la vérité."
      "57": "La réponse de l'arbre."
      "60": "Les deux touchent, ou les deux ratent. Une branche écartée à tort serait attrapée ici."
      "63": "Et elles trouvent le même impact, à la même distance, lue dans la surface touchée."
      "64": "Une tolérance d'un millième de milliardième : c'est le même calcul, le résultat doit être identique."
      "70": "Le piège des centres identiques : une coupe au milieu géométrique bouclerait à l'infini."
      "73": "Neuf sphères concentriques."
      "74": "Même centre, rayons de 1 à 9 : aucune ne peut passer d'un côté sans les autres."
      "76": "Si la construction bouclait, le test ne finirait jamais. Couper par nombre le garantit."
      "83": "Et l'arbre obtenu répond correctement."
    steps:
      - lines: "1-16"
        title: "Ce dont le test a besoin"
        text: "La BVH, la liste qui sert de référence, des sphères, des primitives, un matériau et un générateur aléatoire à graine fixe."
      - lines: "18-30"
        title: "Une sphère grise, prête à ranger"
        text: "Un petit helper enveloppe chaque sphère dans une primitive avec un matériau gris partagé."
      - lines: "32-50"
        title: "Deux scènes identiques"
        text: "200 sphères aléatoires, rangées à la fois dans une liste et dans un arbre."
      - lines: "52-67"
        title: "Comparer 2 000 rayons"
        text: "Pour chaque rayon, l'arbre doit trouver exactement ce que trouve la liste : même impact ou même absence d'impact, même distance."
      - lines: "69-84"
        title: "Des centres identiques"
        text: "Neuf sphères concentriques : la construction doit terminer, et l'arbre doit trouver un impact."
  s06-main-cc:
    notes:
      "1": "Le nœud de BVH entre dans main. C'est le seul fichier qui connaît à la fois la liste et l'arbre."
      "5": "L'arbre par défaut. La liste reste disponible, pour mesurer ce qu'il apporte."
      "9": "En tête de la chaîne : --no-bvh n'attend pas de valeur, il se teste avant les autres."
      "10": "Repasse à la liste."
      "14": "Avec l'arbre, on s'arrête ici, avant de construire la liste."
      "16": "Toute la scène, triangles et sphères, entre dans un seul arbre."
      "17": "LoadedScene attend un HittablePtr quelconque : l'arbre prend la place de la liste sans que le reste de main change."
    steps:
      - lines: "1-6"
        title: "Une option de plus"
        text: "L'include du nœud, et un champ qui choisit entre l'arbre et la liste."
      - lines: "8-11"
        title: "Lire --no-bvh"
        text: "Une option sans valeur, testée en premier."
      - lines: "13-18"
        title: "Renvoyer l'arbre"
        text: "Si la BVH est active, tous les objets entrent dans un arbre, renvoyé à la place de la liste."
  s06-main-stats:
    notes:
      "1": "Toujours sur std::clog, pour ne pas polluer l'image."
      "2": "La ligne dit dans quel mode on a mesuré : deux chiffres ne se comparent qu'en connaissant leur mode."
      "3": "Le mode vient de l'option lue au début."
      "8": "Le temps et le débit, inchangés."
  s06-run:
    notes:
      "1": "Recompile la version optimisée avec la BVH."
      "2": "Les tests tournent sur le build Debug : la BVH doit trouver les mêmes impacts que la liste avant qu'on mesure quoi que ce soit."
      "3": "Le banc d'essai avec l'arbre."
      "4": "Le même, avec la liste : l'écart entre les deux est le gain de la BVH."
      "5": "Le rendu final, avec les réglages par défaut : 600 pixels de large, 64 échantillons, tous les cœurs."
closing: "Un raytracer lent qui rend juste vaut mieux qu'un raytracer rapide qui rend faux : on mesure, on accélère, et on vérifie que l'image n'a pas bougé d'un pixel."
---

Les deux premiers jours suivaient [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html). Une caméra, des sphères, trois matériaux. Ça marche, c'est joli, et ça ne sert à rien dès qu'on veut rendre autre chose qu'une boule.

Aujourd'hui, on sort du livre. Objectif : charger Suzanne, le singe de Blender, et la rendre en un temps raisonnable. Ça demande trois briques qui n'ont rien à voir entre elles, plus une discipline :

- **le triangle**, parce que c'est la seule primitive que les outils 3D exportent vraiment ;
- **le format OBJ**, le plus simple des formats de maillage, lisible avec un éditeur de texte ;
- **la vitesse** : d'abord utiliser tous les cœurs, ensuite ne plus tester chaque triangle pour chaque rayon ;
- et entre les deux, **mesurer**. Sans chiffres, « plus rapide » ne veut rien dire.

Comme les jours précédents, tout le code est là, fichier par fichier, et chaque étape compile. Les chiffres de ce billet ont été mesurés sur un Apple M1 Max (10 cœurs), avec exactement ce code.

Une règle pour toute la journée : **d'abord la version simple, ensuite l'optimisation**. Chaque accélération (sortir tôt du test de triangle, les threads, les tuiles, la BVH) arrive comme une étape à part, après une version naïve qui marche et qui rend une image. Pour chacune : pourquoi elle est nécessaire, ce qui change dans le code, et le chiffre avant / après.

::devlog-section{num="01" kicker="ARCHITECTURE" title="Une forme, un parser, une structure d'accélération, et des threads."}
::

La carte du jour 2 avait déjà réservé les places. On les remplit, et un seul dossier apparaît.

```
src/
├── main.cc                  options en ligne de commande, chrono, scène OBJ
├── math/
│   ├── vec3.h               + axisValue (accès par axe)
│   ├── ray.h, interval.h, rng.h
│   └── aabb.h / aabb.cc     NOUVEAU  boîte englobante, slab test
├── image/image.h, image.cc
├── geometry/
│   ├── shape.h              + boundingBox()
│   ├── sphere.h / .cc       + boîte
│   └── triangle.h / .cc     NOUVEAU  Möller–Trumbore, normales lissées
├── material/material.h, material.cc
├── scene/
│   ├── hittable.h           + boundingBox()
│   ├── primitive.h / .cc    + boîte, demandée à la forme
│   └── hittable_list.h/.cc  + boîte
├── accel/                   NOUVEAU
│   └── bvh.h / bvh.cc       l'arbre de boîtes
├── camera/camera.h, camera.cc
├── integrator/
│   ├── integrator.h         + TraceStats (compteur de rayons)
│   ├── normals.h / .cc, path.h / .cc, sky.h
├── render/
│   └── renderer.h / .cc     tuiles, threads, compteur de rayons
└── io/
    ├── ppm.h / ppm.cc
    └── obj.h / obj.cc       NOUVEAU  parser OBJ + conversion en triangles
tests/
├── ... (jours 1 et 2)
├── triangle_test.cc         NOUVEAU
├── obj_test.cc              NOUVEAU
├── renderer_test.cc         NOUVEAU
├── aabb_test.cc             NOUVEAU
└── bvh_test.cc              NOUVEAU
assets/
└── suzanne.obj              exporté depuis Blender
```

Chaque nouveauté a une place évidente, sauf deux.

**La BVH n'est pas une forme.** On pourrait la ranger dans `geometry/`, à côté du triangle : elle « contient de la géométrie ». Mais elle ne répond pas à la question d'une forme (« où le rayon me touche-t-il, et avec quelle normale ? »). Elle range des objets de la scène, déjà habillés de leur matériau, pour en tester moins. Elle prend des `Hittable` et elle est elle-même un `Hittable` : une autre façon de tenir une liste, plus rapide que `HittableList`. D'où un dossier à part, `accel/` (pour *acceleration structure*), au-dessus de `scene/`. C'est le rangement de pbrt, et c'est ce qui garde `geometry/` pur : il ne connaît toujours ni les matériaux ni la scène.

**`io/obj` a deux rôles qui tirent dans deux directions.**

- Il **lit** un format de fichier : sa place est dans `io/`.
- Il **produit** des triangles : il dépend donc de `geometry/`.

On sépare les deux rôles dans le même fichier. `parseObj` ne connaît que `math/` et renvoie des données brutes, testables sans aucune géométrie. `makeTriangles` fait la conversion, et rend des **formes nues**, sans matériau : `io/` ne connaît que `geometry/`, jamais `material/` ni `scene/`. C'est `main` qui habille chaque triangle avec un matériau, comme il habillait déjà les sphères au jour 2. Si un jour on veut des triangles sans pointeur virtuel pour aller plus vite, seule `makeTriangles` change.

Le graphe du jour 2 gagne deux branches, toujours à sens unique :

```
main ──▶ render ──▶ integrator ──▶ scene ──▶ material ──▶ geometry ──▶ math
  │                                  ▲                       ▲
  ├──▶ accel/bvh ────────────────────┘                       │
  └──▶ io/obj ───────────────────────────────────────────────┘
         │
         └── parseObj : ne dépend que de math (positions, normales, indices)
```

`accel` pointe vers `scene`, jamais l'inverse : la liste ne sait pas qu'une BVH existe, et le renderer non plus. Il reçoit un `const Hittable&`, liste ou arbre, et ne voit pas la différence.

Côté CMake, deux nouveautés. Les fichiers, comme d'habitude. Et les **threads** : sous Linux (le devcontainer), `std::thread` demande de lier la bibliothèque pthread explicitement, sinon l'éditeur de liens se plaint. CMake sait trouver la bonne bibliothèque sur chaque plateforme, et on la donne au cœur du projet, puisque c'est le renderer, dans le cœur, qui crée les threads.

La bibliothèque `r3d_core` dans `CMakeLists.txt` gagne ses nouveaux fichiers et la dépendance aux threads :

```cmake [CMakeLists.txt] id=s01-cmake-core
add_library(r3d_core STATIC
  src/accel/bvh.cc
  src/camera/camera.cc
  src/geometry/sphere.cc
  src/geometry/triangle.cc
  src/image/image.cc
  src/integrator/normals.cc
  src/integrator/path.cc
  src/io/obj.cc
  src/io/ppm.cc
  src/material/material.cc
  src/math/aabb.cc
  src/render/renderer.cc
  src/scene/hittable_list.cc
  src/scene/primitive.cc
)
target_include_directories(r3d_core PUBLIC src)
target_compile_options(r3d_core PUBLIC
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wall -Wextra -Wpedantic>
  $<$<CXX_COMPILER_ID:MSVC>:/W4>
)

find_package(Threads REQUIRED)
target_link_libraries(r3d_core PUBLIC Threads::Threads)
```

L'exécutable de tests, dans le même fichier, compile cinq fichiers de plus :

```cmake [CMakeLists.txt] id=s01-cmake-tests
add_executable(r3d_tests
  tests/vec3_test.cc
  tests/image_test.cc
  tests/camera_test.cc
  tests/sphere_test.cc
  tests/scene_test.cc
  tests/material_test.cc
  tests/triangle_test.cc
  tests/obj_test.cc
  tests/renderer_test.cc
  tests/aabb_test.cc
  tests/bvh_test.cc
)
```

Le modèle : dans Blender, `Add > Mesh > Monkey`, un modificateur Subdivision Surface niveau 2, clic droit `Shade Smooth`, puis l'export décrit en section 03. On obtient 7 872 quads, soit 15 744 triangles. Pour les premiers tests, exporte aussi la version sans subdivision (500 faces, 968 triangles) : tant qu'il n'y a pas de BVH, chaque triangle compte.

::devlog-section{num="02" kicker="LE TRIANGLE" title="Toucher un triangle, et savoir où."}
::

### Pourquoi le triangle

Une sphère, c'est une équation. Un personnage, une chaise, une théière : aucune équation. Ce qu'on sait faire, c'est approcher n'importe quelle surface par des petites facettes planes, comme une boule à facettes approche une sphère.

La facette plane la plus simple, c'est le triangle. Trois points sont toujours dans un même plan. Quatre points, non : un quad peut être tordu, et « le plan du quad » n'existe plus.

Et tout se ramène au triangle. Un quad, c'est deux triangles. Un polygone à huit côtés, six triangles. C'est pour ça que tout le pipeline temps réel (WebGL, Three.js, ton GPU) ne parle qu'en triangles, et que Blender peut tout trianguler au moment d'exporter.

Conséquence directe : si le raytracer sait toucher un triangle, il sait rendre n'importe quel maillage. C'est la primitive universelle.

### L'idée en deux questions

Un rayon arrive vers un triangle. Pour savoir s'il le touche, on se pose deux questions, dans l'ordre.

1. **Le rayon touche-t-il le plan du triangle ?** Le triangle est posé sur un plan infini, comme une étiquette collée sur une vitre. Le rayon traverse la vitre quelque part, sauf s'il lui est parallèle.
2. **Le point d'impact est-il dans le triangle ?** Le rayon a traversé la vitre. Reste à savoir s'il est passé dans l'étiquette ou à côté.

Toute la section tourne autour de ces deux questions. Les formules ne font que les poser proprement.

### La normale : un produit vectoriel, et l'ordre compte

Pour parler du plan, il faut sa normale, la flèche plantée droit dans le plan. Les deux arêtes qui partent de $A$, vers $B$ et vers $C$, sont deux flèches posées à plat dans ce plan. Leur produit vectoriel, vu au jour 1, fabrique justement une flèche perpendiculaire aux deux.

Le produit vectoriel dépend de l'ordre. Échanger $B$ et $C$ retourne la normale. Donc **l'ordre des sommets décide quel côté du triangle est la face avant**.

La convention : les sommets tournent dans le sens antihoraire quand on regarde la face avant. La normale pointe alors vers celui qui regarde. Blender exporte dans cet ordre, et c'est le même que celui de Three.js.

Pour mémoire, la normale et l'intersection rayon / plan. Avec $O$ l'origine du rayon et $\mathbf{D}$ sa direction :

::devlog-formula{label="Étape 1 : rayon contre plan"}
$$
\mathbf{N} = (B - A) \times (C - A)
$$

$$
t = \frac{(A - O) \cdot \mathbf{N}}{\mathbf{D} \cdot \mathbf{N}}
$$

$$
\mathbf{D} \cdot \mathbf{N} \approx 0 \implies \text{rayon parallèle au plan, pas d'impact}
$$
::

La dernière ligne est la première façon de rater : un rayon parallèle à la vitre ne la traverse jamais.

### Dedans ou dehors : doser les trois sommets

Pour la seconde question, l'astuce classique regarde, arête par arête, de quel côté se trouve le point avec un produit vectoriel. Du même côté des trois arêtes : il est dedans. Ça marche, mais c'est trois produits vectoriels de plus, et on jette une information précieuse : **où** dans le triangle on a tapé.

Il y a mieux. Tout point du plan du triangle est un **dosage des trois sommets**. Comme une couleur mélangée à partir de trois pots de peinture : un peu de $A$, un peu de $B$, un peu de $C$, et les trois doses font 100 %.

- Le point est sur $A$ : 100 % de $A$, rien des deux autres.
- Il est au milieu de l'arête $AB$ : moitié $A$, moitié $B$, zéro $C$.
- Il est au centre du triangle : un tiers de chaque.

Ces trois doses s'appellent les **coordonnées barycentriques**. On les note $w$ pour $A$, $u$ pour $B$, $v$ pour $C$.

Elles ont une lecture géométrique directe. Chaque dose est l'aire du petit triangle **opposé** au sommet, divisée par l'aire totale. Quand le point s'approche de $B$, le sous-triangle opposé à $B$ grossit, et $u$ tend vers 1.

Et la seconde question devient gratuite : le point est dans le triangle si et seulement si **les trois doses sont positives**. Dès qu'une dose passe sous zéro, le point est sorti, du côté opposé au sommet correspondant.

::devlog-figure{n="01" caption="Glisse P hors du triangle : le poids du sommet opposé devient négatif. La couleur de P est le mélange des trois sommets, pondéré par u, v, w."}
  :::demo-triangle
  :::
::

La couleur du point dans la démo, c'est exactement ce que fait un fragment shader avec un `varying` : le GPU interpole les attributs des sommets avec les coordonnées barycentriques du pixel. Tu l'utilises depuis des années sans l'avoir écrit.

Pour mémoire, le dosage écrit en formule :

::devlog-formula{label="Coordonnées barycentriques"}
$$
P = w A + u B + v C, \qquad w = 1 - u - v
$$
::

### Möller–Trumbore : les deux questions en un seul calcul

En 1997, Tomas Möller et Ben Trumbore publient [Fast, Minimum Storage Ray/Triangle Intersection](https://www.graphics.cornell.edu/pubs/1997/MT97.pdf). Leur idée : ne pas passer par le plan du tout.

On écrit directement qu'**un point du rayon est un dosage des trois sommets**. Le rayon avance de $t$, le dosage vaut $(u, v)$, et on cherche les trois nombres qui rendent les deux points égaux. Une seule résolution répond aux deux questions à la fois :

- s'il n'y a pas de solution, le rayon est parallèle au plan ;
- s'il y en a une, $u$ et $v$ disent si on est dans le triangle, et $t$ dit à quelle distance.

Bonus : on ne stocke rien de plus que les trois sommets. Pas de normale de plan précalculée.

Pour mémoire, l'équation de départ :

::devlog-formula{label="L'équation de départ"}
$$
O + t\mathbf{D} = (1 - u - v) A + u B + v C
$$
::

On réarrange en posant $\mathbf{E}_1 = B - A$, $\mathbf{E}_2 = C - A$ et $\mathbf{T} = O - A$. Trois équations (x, y, z), trois inconnues (t, u, v) :

::devlog-formula{label="Un système 3 × 3"}
$$
-t\mathbf{D} + u\mathbf{E}_1 + v\mathbf{E}_2 = \mathbf{T}
$$

$$
\begin{bmatrix} -\mathbf{D} & \mathbf{E}_1 & \mathbf{E}_2 \end{bmatrix} \begin{bmatrix} t \\ u \\ v \end{bmatrix} = \mathbf{T}
$$
::

La règle de Cramer résout ce système avec des produits mixtes. En réutilisant habilement les produits vectoriels, on tombe sur cette suite d'étapes, celle que suit le code :

::devlog-formula{label="Möller–Trumbore, étape par étape"}
$$
\mathbf{E}_1 = B - A, \qquad \mathbf{E}_2 = C - A
$$

$$
\mathbf{P} = \mathbf{D} \times \mathbf{E}_2, \qquad \det = \mathbf{E}_1 \cdot \mathbf{P} \qquad (\lvert \det \rvert < \varepsilon \Rightarrow \text{parallèle, raté})
$$

$$
\mathbf{T} = O - A, \qquad u = \frac{\mathbf{T} \cdot \mathbf{P}}{\det} \qquad (u \notin [0, 1] \Rightarrow \text{raté})
$$

$$
\mathbf{Q} = \mathbf{T} \times \mathbf{E}_1, \qquad v = \frac{\mathbf{D} \cdot \mathbf{Q}}{\det} \qquad (v < 0 \ \text{ou}\ u + v > 1 \Rightarrow \text{raté})
$$

$$
t = \frac{\mathbf{E}_2 \cdot \mathbf{Q}}{\det} \qquad (t \notin \left]t_{\min}, t_{\max}\right[ \Rightarrow \text{raté})
$$
::

Les conditions entre parenthèses sont toutes des façons de rater. On peut les vérifier toutes à la fin, ou abandonner dès que l'une échoue. La plupart des rayons ratent la plupart des triangles, et on le sait souvent dès $u$, avant d'avoir calculé $\mathbf{Q}$.

On commence par la version qui vérifie tout à la fin, plus simple à lire. Abandonner tôt sera la première optimisation de la journée, mesurée. Le détail de la dérivation est très bien fait chez [Scratchapixel](https://www.scratchapixel.com/lessons/3d-basic-rendering/ray-tracing-rendering-a-triangle/moller-trumbore-ray-triangle-intersection.html).

### Le déterminant, la face arrière, et epsilon

Le déterminant $\det$ porte deux informations.

- **Sa valeur absolue proche de zéro** : le rayon est quasi parallèle au plan du triangle. Diviser par ça donnerait des $t$ absurdes. On rejette sous un petit epsilon (`1e-8` en `double`).
- **Son signe** : il dit si le rayon arrive par la face avant ou la face arrière. Avec la convention antihoraire, la normale géométrique est $\mathbf{E}_1 \times \mathbf{E}_2$, et $\det < 0$ signifie qu'on tape par derrière.

Faut-il jeter la face arrière (backface culling) ? En rasterisation, souvent oui. En raytracing, presque jamais : un rayon réfracté **à l'intérieur** d'un objet en verre doit pouvoir toucher l'arrière des triangles pour ressortir. On garde les deux faces, et on note de quel côté on a tapé, comme pour la sphère.

::devlog-note{kicker="PIÈGE" tone="accent"}
L'acné de surface revient. Un rayon qui rebondit sur un triangle peut se réintersecter avec ce même triangle à $t \approx 10^{-12}$. Le $t_{\min} = 0.001$ du jour 2 règle le problème, à condition que le triangle respecte l'intervalle qu'on lui passe : `rayT.surrounds(t)`, comme la sphère.
::

### Lisser avec les normales des sommets

Un maillage de sphère en 500 triangles, rendu avec la normale géométrique de chaque facette, ressemble à une boule à facettes. Les modeleurs exportent donc une normale **par sommet**, la moyenne des faces voisines.

Au moment de l'impact, on dose ces trois normales avec les mêmes $u, v, w$ que Möller–Trumbore vient de nous donner. Près de $A$, la normale ressemble à celle de $A$ ; au milieu d'une arête, elle est à mi-chemin. D'une facette à sa voisine, la normale ne saute plus : elle glisse.

C'est exactement le principe du Phong shading. Pour mémoire :

::devlog-formula{label="Normale interpolée (smooth shading)"}
$$
\mathbf{N} = \frac{w\,\mathbf{n}_A + u\,\mathbf{n}_B + v\,\mathbf{n}_C}{\lVert w\,\mathbf{n}_A + u\,\mathbf{n}_B + v\,\mathbf{n}_C \rVert}
$$
::

Deux précautions.

- **Renormaliser après le mélange.** Une moyenne de flèches de longueur 1 est en général plus courte que 1.
- **Décider de la face avec la normale géométrique**, pas la lissée. Sur les silhouettes, la normale lissée et le rayon peuvent se contredire.

Un triangle sans normales de sommets (un OBJ exporté sans `vn`) reçoit trois fois sa normale géométrique. Mélanger trois flèches identiques redonne cette flèche : un seul chemin de code, pas de booléen « lisse ou pas ».

### Le code

L'en-tête `src/geometry/triangle.h` déclare la deuxième `Shape` du projet, après la sphère : un triangle qui sait se faire toucher, construit avec ou sans normales de sommets. Comme la sphère, il ne porte aucun matériau :

```cpp [src/geometry/triangle.h] id=s02-triangle-h
#pragma once

#include "geometry/shape.h"

namespace r3d {

class Triangle final : public Shape {
public:
    Triangle(const Point3& a, const Point3& b, const Point3& c);
    Triangle(const Point3& a,
             const Point3& b,
             const Point3& c,
             const Vec3& normalA,
             const Vec3& normalB,
             const Vec3& normalC);

    std::optional<SurfaceHit> intersect(
            const Ray& ray,
            Interval rayT) const override;

private:
    Point3 a_;
    Point3 b_;
    Point3 c_;
    Vec3 normalA_;
    Vec3 normalB_;
    Vec3 normalC_;
};

}  // namespace r3d
```

Le triangle garde toujours trois normales, même quand il est plat. C'est ce qui permet le chemin de code unique décrit plus haut. Et aucun champ `material_` : la question « de quoi est-il fait ? » se pose une couche plus haut, dans la `Primitive` qui l'enveloppera.

`src/geometry/triangle.cc`, version simple, traduit Möller–Trumbore ligne à ligne :

```cpp [src/geometry/triangle.cc] id=s02-triangle-cc
#include "geometry/triangle.h"

#include <cmath>

namespace r3d {

namespace {

const double PARALLEL_EPSILON = 1e-8;

}  // namespace

Triangle::Triangle(const Point3& a,
                   const Point3& b,
                   const Point3& c)
    : a_(a), b_(b), c_(c) {
    const Vec3 flatNormal = unitVector(cross(b - a, c - a));
    normalA_ = flatNormal;
    normalB_ = flatNormal;
    normalC_ = flatNormal;
}

Triangle::Triangle(const Point3& a,
                   const Point3& b,
                   const Point3& c,
                   const Vec3& normalA,
                   const Vec3& normalB,
                   const Vec3& normalC)
    : a_(a), b_(b), c_(c),
      normalA_(normalA), normalB_(normalB), normalC_(normalC) {}

std::optional<SurfaceHit> Triangle::intersect(
        const Ray& ray,
        Interval rayT) const {
    const Vec3 edge1 = b_ - a_;
    const Vec3 edge2 = c_ - a_;

    const Vec3 p = cross(ray.direction(), edge2);
    const double det = dot(edge1, p);
    if (std::fabs(det) < PARALLEL_EPSILON) {
        return std::nullopt;
    }
    const double inverseDet = 1.0 / det;

    const Vec3 toOrigin = ray.origin() - a_;
    const Vec3 q = cross(toOrigin, edge1);
    const double u = dot(toOrigin, p) * inverseDet;
    const double v = dot(ray.direction(), q) * inverseDet;
    const double t = dot(edge2, q) * inverseDet;

    const bool insideTriangle =
        u >= 0.0 && v >= 0.0 && u + v <= 1.0;
    if (!insideTriangle || !rayT.surrounds(t)) {
        return std::nullopt;
    }

    SurfaceHit hit;
    hit.t = t;
    hit.point = ray.at(t);

    // Front/back is decided by the geometric normal: the
    // interpolated one can disagree on silhouettes.
    const Vec3 geometricNormal =
        unitVector(cross(edge1, edge2));
    hit.frontFace =
        dot(ray.direction(), geometricNormal) < 0.0;

    const double w = 1.0 - u - v;
    const Vec3 blended =
        w * normalA_ + u * normalB_ + v * normalC_;
    const Vec3 shadingNormal = unitVector(blended);
    if (hit.frontFace) {
        hit.normal = shadingNormal;
    } else {
        hit.normal = -shadingNormal;
    }
    return hit;
}

}  // namespace r3d
```

Le premier constructeur calcule la normale géométrique et la donne aux trois sommets. Le corps de `intersect` suit les étapes de la formule une par une, avec les mêmes noms ($u$, $v$, $w$, $t$), et vérifie toutes les conditions de ratage d'un coup, au moment de décider.

Seul le test du déterminant reste au début : diviser par un nombre presque nul donnerait des valeurs absurdes. Et le côté se décide avec la normale géométrique, alors que la normale stockée est la lissée : c'est pour ça que le triangle n'utilise pas `setFaceNormal`, contrairement à la sphère.

### Optimisation : sortir tôt

La version simple est correcte. Elle est aussi gaspilleuse : pour un rayon qui rate le triangle dès $u$ (le cas le plus fréquent de loin), elle calcule quand même $\mathbf{Q}$, un produit vectoriel, $v$ et $t$, soit trois produits scalaires de plus, pour rien.

**Pourquoi.** Tant qu'il n'y a pas de BVH, chaque rayon teste chaque triangle : ce test est le cœur de la boucle chaude. Mesuré avec le banc d'essai de la section 05 (Suzanne subdivisée, 15 744 triangles, 200 × 112, 4 échantillons, un thread, sans BVH, médiane de trois) : **19,5 s** avec la version simple.

**Ce qui change.** On découpe la vérification et on place chaque morceau juste après le calcul dont il dépend. Dans `src/geometry/triangle.cc`, le bloc entre `inverseDet` et `SurfaceHit hit;` devient :

```cpp [src/geometry/triangle.cc] id=s02-triangle-early
    const Vec3 toOrigin = ray.origin() - a_;
    const double u = dot(toOrigin, p) * inverseDet;
    if (u < 0.0 || u > 1.0) {
        return std::nullopt;
    }

    const Vec3 q = cross(toOrigin, edge1);
    const double v = dot(ray.direction(), q) * inverseDet;
    if (v < 0.0 || u + v > 1.0) {
        return std::nullopt;
    }

    const double t = dot(edge2, q) * inverseDet;
    if (!rayT.surrounds(t)) {
        return std::nullopt;
    }
```

Les conditions acceptées sont exactement les mêmes ($u \le 1$ découle de $v \ge 0$ et $u + v \le 1$), donc les impacts aussi : l'image sort identique au bit près. Seul l'ordre du travail change.

**Avant / après.** 19,5 s → **9,6 s**, deux fois plus rapide pour quelques lignes déplacées. Les chiffres des sections suivantes sont mesurés avec cette version. Les blocs de code de la suite (section 06 comprise) continuent de montrer la version lisible, plus facile à relire : dans ton code, remplace le milieu de `intersect` par ce bloc, rien d'autre ne bouge.

Remarque ce qui **ne change pas** : ni les matériaux, ni l'intégrateur, ni le renderer, ni `Primitive`, ni `HittableList`. Aucun de ces fichiers n'est rouvert. Le triangle est une `Shape` de plus, qui respecte le contrat de l'interface : `intersect` rend un `SurfaceHit`, et tout ce qui est au-dessus ignore qui l'a produit.

C'est le deuxième cas concret de `Shape`. Au jour 2, l'interface est née avec la sphère seule, et c'était un pari : une interface pour une seule classe ressemble beaucoup à une abstraction « au cas où ». Le triangle encaisse le pari, il entre sans rien toucher. C'est exactement ce que promet le principe ouvert / fermé : on étend le programme en ajoutant un fichier, pas en modifiant ceux qui marchent.

### Les tests du triangle

Les tests couvrent l'impact de face, les deux façons de rater (hors des arêtes, rayon parallèle), la face arrière, et l'interpolation : au milieu de l'arête $AB$, la normale doit être exactement à mi-chemin entre $\mathbf{n}_A$ et $\mathbf{n}_B$, renormalisée.

Tous utilisent le même triangle, posé à plat dans le plan $z = 0$, et des rayons qui tombent à la verticale. Les valeurs attendues se lisent sur un dessin, sans calculatrice. Aucun ne passe de matériau : le triangle n'en a pas, la géométrie se teste seule.

`tests/triangle_test.cc` vérifie chaque façon de toucher et de rater :

```cpp [tests/triangle_test.cc] id=s02-triangle-test
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>

#include <limits>
#include <optional>

#include "geometry/triangle.h"

using Catch::Matchers::WithinAbs;
using r3d::Point3;
using r3d::Ray;
using r3d::Vec3;

namespace {

const double INFINITE_DISTANCE =
    std::numeric_limits<double>::infinity();
const r3d::Interval ANY_FORWARD{0.001, INFINITE_DISTANCE};
const r3d::Triangle TRIANGLE(Point3{0, 0, 0},
                             Point3{1, 0, 0},
                             Point3{0, 1, 0});
const Vec3 DOWN_Z{0, 0, -1};

}  // namespace

TEST_CASE("a ray through the triangle hits its front",
          "[triangle]") {
    const Ray ray{Point3{0.25, 0.25, 2}, DOWN_Z};
    const std::optional<r3d::SurfaceHit> hit =
        TRIANGLE.intersect(ray, ANY_FORWARD);
    REQUIRE(hit.has_value());
    REQUIRE_THAT(hit->t, WithinAbs(2.0, 1e-12));
    REQUIRE(hit->frontFace);
    REQUIRE_THAT(hit->normal.z, WithinAbs(1.0, 1e-12));
}

TEST_CASE("a ray outside the edges misses", "[triangle]") {
    const Ray pastHypotenuse{Point3{0.8, 0.8, 2}, DOWN_Z};
    const Ray leftOfEdge{Point3{-0.1, 0.5, 2}, DOWN_Z};
    REQUIRE_FALSE(
        TRIANGLE.intersect(pastHypotenuse, ANY_FORWARD));
    REQUIRE_FALSE(TRIANGLE.intersect(leftOfEdge, ANY_FORWARD));
}

TEST_CASE("a parallel ray misses", "[triangle]") {
    const Ray ray{Point3{0.25, 0.25, 1}, Vec3{1, 0, 0}};
    REQUIRE_FALSE(TRIANGLE.intersect(ray, ANY_FORWARD));
}

TEST_CASE("the back face is hit, flipped", "[triangle]") {
    const Ray ray{Point3{0.25, 0.25, -2}, Vec3{0, 0, 1}};
    const std::optional<r3d::SurfaceHit> hit =
        TRIANGLE.intersect(ray, ANY_FORWARD);
    REQUIRE(hit.has_value());
    REQUIRE_FALSE(hit->frontFace);
    REQUIRE_THAT(hit->normal.z, WithinAbs(-1.0, 1e-12));
}

TEST_CASE("vertex normals are interpolated", "[triangle]") {
    const r3d::Triangle smooth(Point3{0, 0, 0},
                               Point3{1, 0, 0},
                               Point3{0, 1, 0},
                               Vec3{0, 0, 1},
                               Vec3{1, 0, 0},
                               Vec3{0, 0, 1});
    const Ray ray{Point3{0.5, 0.0, 2}, DOWN_Z};
    const std::optional<r3d::SurfaceHit> hit =
        smooth.intersect(ray, ANY_FORWARD);
    REQUIRE(hit.has_value());
    // u = 0.5: halfway between nA = +z and nB = +x.
    REQUIRE_THAT(hit->normal.x, WithinAbs(0.70710678, 1e-6));
    REQUIRE_THAT(hit->normal.z, WithinAbs(0.70710678, 1e-6));
}
```

::devlog-section{num="03" kicker="LE FORMAT OBJ" title="Un maillage, c'est un fichier texte."}
::

Le triangle sait se faire toucher. Reste à en avoir des milliers, et personne ne les tape à la main : un vrai modèle sort d'un modeleur, sous forme de fichier. Le plus simple de tous les formats, c'est l'OBJ.

### Deux listes, et des renvois de l'une à l'autre

Avant le format, l'idée. Un maillage, ce n'est pas une pile de triangles posés côte à côte. C'est **deux listes** :

- une liste de **sommets** : des points dans l'espace, numérotés ;
- une liste de **faces** : chaque face ne contient aucune coordonnée, seulement les numéros des sommets qu'elle relie.

Pense à un jeu de « relie les points ». La feuille porte des points numérotés, et la consigne dit « trace 1, 2, 3 ». La consigne ne répète jamais où sont les points.

Pourquoi pas directement trois points par triangle ? Parce qu'un sommet est partagé. Sur une surface fermée, chaque sommet appartient en moyenne à six triangles. Le stocker une seule fois et le citer par son numéro, c'est six fois moins de coordonnées, et surtout aucune chance que deux copies du même point divergent et ouvrent une fissure. C'est exactement ce que fait une `BufferGeometry` indexée dans Three.js : un tableau de positions, un tableau d'indices.

### Lisible à l'œil nu

Le format Wavefront OBJ date des années 80, et il a survécu parce qu'il est bête : du texte, une instruction par ligne, un mot-clé en tête. Tu peux l'ouvrir dans VS Code et comprendre ce qu'il y a dedans. La [spécification complète](https://paulbourke.net/dataformats/obj/) est longue, mais on n'en utilise qu'un dixième.

Voici un carré complet, avec ses deux listes :

```bash id=s03-obj-sample
# quatre positions, une normale, une coordonnée de texture
v  0.0 0.0 0.0
v  1.0 0.0 0.0
v  1.0 1.0 0.0
v  0.0 1.0 0.0
vn 0.0 0.0 1.0
vt 0.0 0.0
# un quad : quatre indices de positions
f  1 2 3 4
# un triangle, avec v/vt/vn pour chaque sommet
f  1/1/1 2/1/1 3/1/1
```

Un commentaire commence par `#` et occupe toute la ligne. Certains fichiers en mettent en fin de ligne, mais beaucoup de parsers ne le gèrent pas : ne compte pas dessus.

Les quatre mots-clés qui comptent :

- `v x y z` : une position.
- `vn x y z` : une normale.
- `vt u v` : une coordonnée de texture (ignorée pour l'instant).
- `f ...` : une face, qui référence les listes précédentes par **index**.

### Les indices, là où tout se joue

Trois règles à graver.

1. **Les indices commencent à 1.** Pas à 0. Le classique bug du premier soir : un décalage de un, et le maillage devient un hérisson de triangles qui partent dans tous les sens.
2. **Chaque liste a sa propre numérotation.** Dans `f 3/7/2`, c'est le 3ᵉ `v`, le 7ᵉ `vt` et la 2ᵉ `vn`. Les trois pools sont indépendants.
3. **Un index négatif est relatif.** `-1` veut dire « le dernier sommet lu **jusqu'ici** », pas le dernier du fichier. C'est rare dans les exports Blender, fréquent dans les fichiers générés par script.

Et les variantes d'un même sommet de face :

::devlog-formula{label="Les quatre formes d'un sommet de face"}
`f 1 2 3              position seule`

`f 1/4 2/5 3/6        position / texture`

`f 1/4/7 2/5/8 3/6/9  position / texture / normale`

`f 1//7 2//8 3//9     position // normale (pas de texture)`
::

Le cas `1//7` est celui qui casse les parsers trop optimistes : le champ du milieu est vide. On cherche les `/` un par un, et un champ vide veut dire « absent ».

### Quads et n-gons : l'éventail

Une ligne `f` peut avoir plus de trois sommets. Notre raytracer ne connaît que les triangles, il faut donc découper.

L'image : un éventail qu'on déplie. On plante le pivot sur le premier sommet, et chaque baleine part de lui vers un sommet du bord. Entre deux baleines voisines, un triangle. C'est la méthode la plus simple, l'**éventail** (fan).

Pour mémoire :

::devlog-formula{label="Triangulation en éventail d'une face à n sommets"}
$$
(v_0, v_1, v_2),\ (v_0, v_2, v_3),\ \dots,\ (v_0, v_{n-2}, v_{n-1})
$$

$$
n \text{ sommets} \;\longrightarrow\; n - 2 \text{ triangles}
$$
::

L'éventail est correct pour tout polygone **convexe**, et c'est ce que sortent les modeleurs dans 99 % des cas. Sur un n-gon concave (une forme en L), certaines diagonales sortent du polygone : le résultat est faux. La parade n'est pas dans le parser : on demande à Blender de trianguler à l'export.

::devlog-figure{n="02" caption="Quatre lignes v numérotées à partir de 1, une face f qui les cite. L'éventail ajoute la diagonale 1–3 (pointillés) ; en C++, chaque index perd 1."}
  :::schema-obj
  :::
::

### Exporter depuis Blender

`File > Export > Wavefront (.obj)`. Les options qui comptent :

- **Geometry > Triangulated Mesh** : coche-la pour un vrai modèle. Blender gère les n-gons concaves correctement, et ton éventail ne sert que de filet de sécurité. Pour Suzanne, qui n'a que des quads convexes, on peut la laisser décochée : c'est un bon test de l'éventail.
- **Normals** : coche, sinon pas de smooth shading.
- **UV Coordinates** : utile plus tard, inoffensif maintenant.
- **Apply Modifiers** : coche, sinon la Subdivision Surface n'est pas exportée.
- **Forward Axis / Up Axis** : par défaut `-Z` et `Y`. Blender travaille en Z vers le haut, mais l'export convertit en Y vers le haut. C'est la convention de notre caméra depuis le jour 1, comme celle de Three.js. Si ton modèle arrive couché sur le dos, c'est ici que ça se règle.

Range le fichier dans `assets/` à la racine du dépôt. Ouvre-le : les lignes `f` ressemblent à `f 3523/1/3523 3524/2/3524 3527/3/3527 3526/4/3526`, quatre sommets au format complet.

### Parser ligne par ligne

Pas besoin de bibliothèque. Le schéma est toujours le même, et il tient en trois gestes :

1. lire une ligne, et compter les lignes au passage pour les messages d'erreur ;
2. découper la ligne en mots séparés par des espaces, et regarder le premier : c'est le mot-clé ;
3. aiguiller selon le mot-clé, et convertir les mots suivants en nombres.

Un sommet de face comme `3/7/2` demande un geste de plus : couper le mot aux `/`, puis convertir chaque morceau en entier.

Ce qu'on **ignore** sans remords : `vt` (pas encore de textures), `mtllib` et `usemtl` (les matériaux, dans un fichier `.mtl` à part), `s` (groupes de lissage), `o` et `g` (noms d'objets et de groupes). Ignorer ne veut pas dire planter : une ligne inconnue est sautée en silence.

### Le parser rend des numéros, pas des triangles

Choix de design. Le parser ne produit pas de triangles, mais des **indices** : des positions, des normales, et pour chaque triangle trois paires (position, normale). C'est la forme du fichier, les deux listes et les renvois, débarrassée du texte.

Deux bénéfices. `parseObj` reste indépendant de la géométrie. Et on peut tester l'éventail ou les index négatifs sans construire un seul `Triangle`.

Les indices sont convertis en base 0 dès la lecture : le reste du programme ne voit jamais la convention OBJ. Un index absent, comme la normale dans `f 1 2 3`, vaut `-1`.

Le header `src/io/obj.h` décrit ces trois formes de données et les trois fonctions qui les produisent puis les consomment :

```cpp [src/io/obj.h] id=s03-obj-h
#pragma once

#include <istream>
#include <memory>
#include <string>
#include <vector>

#include "geometry/shape.h"
#include "math/vec3.h"

namespace r3d {

struct ObjIndex {
    int position = -1;
    int normal = -1;
};

struct ObjTriangle {
    ObjIndex a;
    ObjIndex b;
    ObjIndex c;
};

struct ObjMesh {
    std::vector<Point3> positions;
    std::vector<Vec3> normals;
    std::vector<ObjTriangle> triangles;
};

ObjMesh parseObj(std::istream& in);
ObjMesh loadObj(const std::string& path);

std::vector<std::shared_ptr<const Shape>> makeTriangles(
        const ObjMesh& mesh);

}  // namespace r3d
```

Le travail est coupé en trois étages : `loadObj` ouvre le fichier, `parseObj` lit le texte, `makeTriangles` construit la géométrie. Même choix que `writePpm` au jour 1 : le parser ne sait pas d'où vient le texte. En production, `loadObj` lui passe un fichier ouvert. Dans un test, on lui passe trois lignes d'OBJ écrites en dur. Pas de fichier temporaire, pas de mock.

`makeTriangles` rend des `std::shared_ptr<const Shape>` et ne prend aucun matériau. C'est voulu : `io/obj.h` n'inclut que `geometry/shape.h`, jamais `material/` ni `scene/`. Le parser traduit un format de fichier en géométrie, point. Choisir de quoi le modèle est fait, c'est le travail de celui qui assemble la scène : `main`.

### Une erreur qui dit où

Un fichier OBJ peut être faux : un nombre illisible, une face qui cite le sommet 0, une face qui cite un sommet pas encore lu. Le parser refuse alors d'aller plus loin, et il le dit avec le numéro de ligne.

Trois vérifications portent tout le travail :

- **un champ doit être lu en entier.** `"12abc"` est une erreur, pas `12`. On convertit, puis on vérifie qu'il ne reste rien derrière ;
- **un index est vérifié contre la taille actuelle de sa liste**, pas contre la taille finale. C'est ce qui rend les index négatifs corrects (« relatif à ce qui a été lu jusqu'ici ») et ce qui attrape les références en avant ;
- **une face a au moins trois sommets.**

La conversion passe par les flux de la bibliothèque standard. C'est plus lent que les fonctions de conversion spécialisées, mais le parsing se fait une fois, avant le rendu, et ne pèse rien.

Dernier détail, côté géométrie : les normales sont renormalisées à la conversion. Blender exporte des normales unitaires, mais un fichier écrit à la main ou par script n'a aucune garantie, et la règle du jour 2 tient : une normale sort de la géométrie déjà unitaire.

Le fichier `src/io/obj.cc` contient le parser complet, ses petites aides, et la conversion en triangles :

```cpp [src/io/obj.cc] id=s03-obj-cc
#include "io/obj.h"

#include <cstddef>
#include <fstream>
#include <sstream>
#include <stdexcept>

#include "geometry/triangle.h"

namespace r3d {

namespace {

std::runtime_error parseError(int lineNumber,
                              const std::string& message) {
    const std::string where =
        "OBJ, ligne " + std::to_string(lineNumber);
    return std::runtime_error(where + " : " + message);
}

int parseInteger(const std::string& field, int lineNumber) {
    std::istringstream stream(field);
    int value = 0;
    stream >> value;
    const bool readWholeField =
        !stream.fail() && stream.eof();
    if (!readWholeField) {
        throw parseError(lineNumber,
                         "index illisible '" + field + "'");
    }
    return value;
}

int resolveIndex(const std::string& field,
                 std::size_t listSize,
                 int lineNumber) {
    const int rawIndex = parseInteger(field, lineNumber);
    const int size = static_cast<int>(listSize);

    // OBJ counts from 1; negative indices count back from the
    // last element read so far.
    int index = 0;
    if (rawIndex > 0) {
        index = rawIndex - 1;
    } else {
        index = size + rawIndex;
    }

    if (rawIndex == 0 || index < 0 || index >= size) {
        const std::string message = "index " +
            std::to_string(rawIndex) + " hors limites";
        throw parseError(lineNumber, message);
    }
    return index;
}

ObjIndex parseFaceVertex(const std::string& token,
                         const ObjMesh& mesh,
                         int lineNumber) {
    ObjIndex index;
    const std::size_t firstSlash = token.find('/');
    if (firstSlash == std::string::npos) {
        index.position = resolveIndex(
            token, mesh.positions.size(), lineNumber);
        return index;
    }

    const std::string positionField =
        token.substr(0, firstSlash);
    index.position = resolveIndex(
        positionField, mesh.positions.size(), lineNumber);

    const std::size_t secondSlash =
        token.find('/', firstSlash + 1);
    if (secondSlash == std::string::npos) {
        return index;
    }
    const std::string normalField =
        token.substr(secondSlash + 1);
    if (!normalField.empty()) {
        index.normal = resolveIndex(
            normalField, mesh.normals.size(), lineNumber);
    }
    return index;
}

Vec3 readVec3(std::istringstream& fields, int lineNumber) {
    Vec3 v;
    fields >> v.x;
    fields >> v.y;
    fields >> v.z;
    if (fields.fail()) {
        throw parseError(lineNumber,
                         "trois nombres attendus");
    }
    return v;
}

}  // namespace

ObjMesh parseObj(std::istream& in) {
    ObjMesh mesh;
    std::string line;
    int lineNumber = 0;

    while (std::getline(in, line)) {
        ++lineNumber;
        std::istringstream fields(line);
        std::string keyword;
        fields >> keyword;

        if (keyword.empty() || keyword[0] == '#') {
            continue;
        }

        if (keyword == "v") {
            const Point3 point = readVec3(fields, lineNumber);
            mesh.positions.push_back(point);
        } else if (keyword == "vn") {
            const Vec3 normal = readVec3(fields, lineNumber);
            mesh.normals.push_back(normal);
        } else if (keyword == "f") {
            std::vector<ObjIndex> polygon;
            std::string token;
            while (fields >> token) {
                const ObjIndex vertex =
                    parseFaceVertex(token, mesh, lineNumber);
                polygon.push_back(vertex);
            }
            if (polygon.size() < 3) {
                const std::string message =
                    "une face a au moins trois sommets";
                throw parseError(lineNumber, message);
            }
            const std::size_t count = polygon.size();
            for (std::size_t i = 1; i + 1 < count; ++i) {
                const ObjTriangle triangle{
                    polygon[0], polygon[i], polygon[i + 1]};
                mesh.triangles.push_back(triangle);
            }
        }
    }
    return mesh;
}

ObjMesh loadObj(const std::string& path) {
    std::ifstream file(path);
    if (!file.is_open()) {
        throw std::runtime_error(
            "OBJ : impossible d'ouvrir " + path);
    }
    return parseObj(file);
}

std::vector<std::shared_ptr<const Shape>> makeTriangles(
        const ObjMesh& mesh) {
    std::vector<std::shared_ptr<const Shape>> triangles;

    for (const ObjTriangle& face : mesh.triangles) {
        const Point3 pa = mesh.positions[face.a.position];
        const Point3 pb = mesh.positions[face.b.position];
        const Point3 pc = mesh.positions[face.c.position];

        const bool hasNormals = face.a.normal >= 0
            && face.b.normal >= 0 && face.c.normal >= 0;
        if (hasNormals) {
            const Vec3 na =
                unitVector(mesh.normals[face.a.normal]);
            const Vec3 nb =
                unitVector(mesh.normals[face.b.normal]);
            const Vec3 nc =
                unitVector(mesh.normals[face.c.normal]);
            triangles.push_back(std::make_shared<Triangle>(
                pa, pb, pc, na, nb, nc));
        } else {
            triangles.push_back(std::make_shared<Triangle>(
                pa, pb, pc));
        }
    }
    return triangles;
}

}  // namespace r3d
```

::devlog-note{kicker="PIÈGE"}
Les erreurs de parsing doivent dire **où**. « Index invalide » ne t'aide pas sur un fichier de 40 000 lignes. « OBJ, ligne 18231 : index 0 hors limites » si. C'est tout le rôle du compteur à côté du `getline`.
::

### Un test par règle du format

Les tests n'ouvrent aucun fichier : chacun écrit quelques lignes d'OBJ dans une chaîne et la donne au parser. Chacun cible une règle du format : la base 1, l'éventail, les quatre formes de sommet, les index négatifs, les mots-clés inconnus, les index hors limites.

Les attendus se lisent sur le texte du test, sans lancer le code. Un quad `1 2 3 4` donne deux triangles, et le second est `(1, 3, 4)`, soit `(0, 2, 3)` une fois chaque index diminué de 1.

`tests/obj_test.cc` vérifie ces six règles :

```cpp [tests/obj_test.cc] id=s03-obj-test
#include <catch2/catch_test_macros.hpp>

#include <sstream>
#include <stdexcept>

#include "io/obj.h"

TEST_CASE(
    "positions and a triangle are parsed, "
    "indices become 0-based",
    "[obj]") {
    std::istringstream in(
        "# a comment\n"
        "v 0 0 0\n"
        "v 1 0 0\n"
        "v 0 1 0\n"
        "f 1 2 3\n");
    const r3d::ObjMesh mesh = r3d::parseObj(in);

    REQUIRE(mesh.positions.size() == 3);
    REQUIRE(mesh.triangles.size() == 1);
    REQUIRE(mesh.triangles[0].a.position == 0);
    REQUIRE(mesh.triangles[0].c.position == 2);
    REQUIRE(mesh.triangles[0].a.normal == -1);
}

TEST_CASE(
    "a quad is split into a fan of two triangles", "[obj]") {
    std::istringstream in(
        "v 0 0 0\nv 1 0 0\nv 1 1 0\nv 0 1 0\nf 1 2 3 4\n");
    const r3d::ObjMesh mesh = r3d::parseObj(in);

    REQUIRE(mesh.triangles.size() == 2);
    REQUIRE(mesh.triangles[1].a.position == 0);
    REQUIRE(mesh.triangles[1].b.position == 2);
    REQUIRE(mesh.triangles[1].c.position == 3);
}

TEST_CASE(
    "the four face vertex forms are understood", "[obj]") {
    std::istringstream in(
        "v 0 0 0\nv 1 0 0\nv 0 1 0\n"
        "vt 0 0\n"
        "vn 0 0 1\n"
        "f 1 2 3\n"
        "f 1/1 2/1 3/1\n"
        "f 1/1/1 2/1/1 3/1/1\n"
        "f 1//1 2//1 3//1\n");
    const r3d::ObjMesh mesh = r3d::parseObj(in);

    REQUIRE(mesh.triangles.size() == 4);
    REQUIRE(mesh.triangles[1].a.normal == -1);
    REQUIRE(mesh.triangles[2].a.normal == 0);
    REQUIRE(mesh.triangles[3].a.normal == 0);
}

TEST_CASE(
    "negative indices are relative to what was read so far",
    "[obj]") {
    std::istringstream in(
        "v 0 0 0\nv 1 0 0\nv 0 1 0\nf -3 -2 -1\nv 5 5 5\n");
    const r3d::ObjMesh mesh = r3d::parseObj(in);

    REQUIRE(mesh.triangles[0].a.position == 0);
    REQUIRE(mesh.triangles[0].c.position == 2);
}

TEST_CASE("unknown keywords are skipped", "[obj]") {
    std::istringstream in(
        "mtllib scene.mtl\no Cube\ns 1\n"
        "v 0 0 0\nv 1 0 0\nv 0 1 0\n"
        "usemtl red\nf 1 2 3\n");
    REQUIRE(r3d::parseObj(in).triangles.size() == 1);
}

TEST_CASE("an out-of-range index is reported", "[obj]") {
    std::istringstream zero(
        "v 0 0 0\nv 1 0 0\nv 0 1 0\nf 0 1 2\n");
    REQUIRE_THROWS_AS(
        r3d::parseObj(zero), std::runtime_error);

    std::istringstream tooBig(
        "v 0 0 0\nv 1 0 0\nv 0 1 0\nf 1 2 4\n");
    REQUIRE_THROWS_AS(
        r3d::parseObj(tooBig), std::runtime_error);
}
```

### Premier rendu d'un maillage

Le `main.cc` du jour 2 est remplacé par une scène minimale : le modèle, en terre cuite mate, posé sur le sol. Le chemin du fichier vient de la ligne de commande, avec la version légère par défaut.

Une erreur de parsing ne doit pas faire planter le programme sans un mot. `main` l'attrape, affiche le message, celui qui contient le numéro de ligne, et sort avec un code d'échec. Un script qui enchaîne les rendus voit ainsi que celui-ci a raté.

Le sol est une sphère de rayon 1000 dont le sommet affleure à $y = -0.98$, juste sous le menton de Suzanne (ses sommets descendent à $y \approx -0.97$).

Les triangles sortent de `makeTriangles` nus. `main` les habille un par un avec un petit helper, `place(shape, material)`, qui construit la `Primitive` associant la forme et son matériau, comme `ball` au jour 2. C'est cette `Primitive` qui entre dans la liste. Le même pointeur `clay` est partagé par les 968 primitives : un seul matériau en mémoire. Le rendu passe par le même `render(camera, world, integrator, settings)` qu'au jour 2, avec un `PathIntegrator` de profondeur 10.

Le nouveau `src/main.cc` charge le modèle, habille chaque triangle, ajoute le sol et lance le rendu :


```cpp [src/main.cc] id=s03-main
#include <cstdlib>
#include <exception>
#include <iostream>
#include <memory>
#include <string>
#include <utility>
#include <vector>

#include "camera/camera.h"
#include "geometry/sphere.h"
#include "integrator/path.h"
#include "io/obj.h"
#include "io/ppm.h"
#include "material/material.h"
#include "render/renderer.h"
#include "scene/hittable_list.h"
#include "scene/primitive.h"

namespace {

r3d::HittablePtr place(
        std::shared_ptr<const r3d::Shape> shape,
        std::shared_ptr<const r3d::Material> material) {
    return std::make_shared<r3d::Primitive>(
        std::move(shape), std::move(material));
}

}  // namespace

int main(int argc, char** argv) {
    try {
        std::string modelPath = "assets/suzanne_low.obj";
        if (argc > 1) {
            modelPath = argv[1];
        }

        r3d::HittableList world;
        const auto clay = std::make_shared<r3d::Lambertian>(
            r3d::Color{0.8, 0.35, 0.25});
        const r3d::ObjMesh mesh = r3d::loadObj(modelPath);
        const std::vector<std::shared_ptr<const r3d::Shape>>
            triangles = r3d::makeTriangles(mesh);
        for (const std::shared_ptr<const r3d::Shape>& triangle :
             triangles) {
            world.add(place(triangle, clay));
        }

        const auto ground = std::make_shared<r3d::Lambertian>(
            r3d::Color{0.5, 0.5, 0.5});
        world.add(place(std::make_shared<r3d::Sphere>(
            r3d::Point3{0, -1000.98, 0}, 1000), ground));

        r3d::CameraSettings cameraSettings;
        cameraSettings.verticalFov = 35.0;
        cameraSettings.lookFrom = r3d::Point3{0, 0.8, 5.5};
        cameraSettings.lookAt = r3d::Point3{0, -0.1, 0};
        const r3d::Camera camera(cameraSettings);

        const r3d::PathIntegrator integrator(10);

        r3d::RenderSettings renderSettings;
        renderSettings.samplesPerPixel = 16;

        const r3d::Image image = r3d::render(
            camera, world, integrator, renderSettings);
        r3d::writePpm(std::cout, image);
        return EXIT_SUCCESS;
    } catch (const std::exception& error) {
        std::cerr << "Erreur : " << error.what() << '\n';
        return EXIT_FAILURE;
    }
}
```

Le chemin `assets/...` est relatif au **dossier courant**, pas à l'exécutable : lance le programme depuis la racine du dépôt.

```bash id=s03-run
cmake --build build-release
./build-release/r3d assets/suzanne_low.obj > suzanne.ppm
```

::devlog-your-render{src="/renders/r3d/jour-3-obj.png" alt="Suzanne en basse résolution, terre cuite mate, posée sur un sol gris" caption="Rendu de référence · 968 triangles, normales lissées · 400 × 225, 16 échantillons, un cœur, sans BVH"}
::

Les facettes sont visibles sur la silhouette (la géométrie est grossière), mais pas sur les surfaces : c'est le lissage des normales qui fait son travail. Essaie le modèle subdivisé, `assets/suzanne.obj` : seize fois plus de triangles, donc seize fois plus lent. Les deux sections suivantes s'en occupent.

::devlog-section{num="04" kicker="MULTITHREAD" title="Dix cœurs, et un seul qui travaille."}
::

### Un cœur au travail, neuf qui regardent

Lance ton rendu et ouvre le moniteur d'activité : un cœur à 100 %, les neuf autres au repos.

Le système n'y est pour rien. Notre programme est une seule suite d'instructions : une boucle qui prend un pixel, le calcule, passe au suivant. Une suite d'instructions avance sur un seul cœur à la fois. Les autres cœurs ne font rien parce que personne ne leur a rien donné.

Pour les occuper, il faut plusieurs suites d'instructions qui avancent en même temps. Chacune s'appelle un **thread**.

### Dix peintres devant le même mur

Imagine un grand mur à peindre, et un seul peintre. Pour aller plus vite, tu en embauches dix. Ils ont le même mur, le même plan, les mêmes pots. Chacun a son pinceau.

Un thread, c'est un de ces peintres. Tous les threads d'un programme voient la même mémoire : la même scène, la même caméra, la même image. C'est ce qui les rend efficaces, il n'y a rien à copier. C'est aussi ce qui les rend dangereux : rien n'empêche deux d'entre eux de toucher la même chose.

Un raytracer est l'exemple d'école de ce qu'on appelle un problème *embarrassingly parallel* : la couleur d'un pixel ne dépend d'aucun autre pixel. Chaque rayon lit la scène, ne la modifie jamais, et écrit un seul pixel. Pas de dépendance, pas de communication : il suffit de distribuer les pixels entre les threads.

Il reste à le faire sans que les peintres se gênent.

### Deux peintres sur la même case

Le danger a un nom : la **course aux données** (*data race*). Deux threads touchent la même case mémoire en même temps, et au moins l'un des deux écrit.

Deux peintres posent leur pinceau au même endroit, l'un en rouge, l'autre en bleu. La couleur qui reste dépend de celui qui est passé en dernier, et ça change à chaque fois. Rien ne casse, rien ne prévient : le mur est juste faux, et pas de la même façon d'une exécution à l'autre.

En C++, c'est même pire qu'un bug : c'est un comportement indéfini. Le compilateur optimise en supposant qu'aucune course n'existe. S'il y en a une, il ne promet plus rien sur ce que fait le programme.

Trois choses sont partagées par tous les threads, et chacune a sa règle : l'image, où l'on écrit ; la scène, qu'on lit ; le générateur aléatoire, qui change à chaque tirage.

### L'image : chacun ses pixels

La règle qui rend tout ça sûr sans un seul verrou : **chaque pixel n'est écrit que par un seul thread**.

Deux threads qui écrivent à deux indices différents d'un même `std::vector` ne touchent pas la même case. Il n'y a pas de course, donc rien à protéger. Il faut seulement que le tableau ne bouge pas pendant le rendu : l'`Image` est allouée une fois, avant de lancer les threads, et plus jamais redimensionnée.

### La scène : lecture seule

Ce qui reste partagé : la scène, la caméra, les matériaux, et maintenant l'intégrateur. Dix peintres peuvent lire le même plan en même temps, tant que personne ne griffonne dessus. Une course demande au moins une écriture : lire en parallèle est toujours sûr tant que personne n'écrit.

Encore faut-il en être certain. Ils sont tous passés par `const&`, et toutes leurs méthodes sont `const` depuis le jour 1 : `hit`, `sampleRay`, `scatter`, et `radiance` depuis le jour 2. Le compilateur tient la promesse pour nous. Un thread qui tenterait de modifier la scène, ou le `maxDepth_` du `PathIntegrator`, ne compilerait pas. C'est ce qu'annonçait la caméra immuable du jour 1.

### Le générateur aléatoire : la décision du jour 2 paie

Le générateur, lui, n'est pas en lecture seule : tirer un nombre fait avancer son état.

Le livre définit un `random_double()` qui s'appuie sur un générateur `static`, partagé par tout le programme. En multithread, c'est un état partagé modifié à chaque appel par tous les threads : une course aux données, deux threads qui écrivent la même mémoire en même temps. Comportement indéfini, pas juste un bug. Et `std::rand()` n'est pas mieux : selon la bibliothèque standard, il n'est pas garanti thread-safe, ou il l'est grâce à un verrou interne, ce qui sérialise tes threads sur l'appel le plus fréquent du programme.

Chez nous, `Rng` est déjà un paramètre de `radiance`. Il suffit d'en créer plusieurs. Mais pas un par thread : un par **morceau d'image**, avec une graine calculée à partir de sa position dans l'image.

Pourquoi pas un par thread ? Parce que les nombres qu'un pixel recevrait dépendraient alors du thread qui l'a rendu et de ce que ce thread a rendu avant. Changer le nombre de threads changerait l'image. Avec une graine par morceau, chaque morceau tire toujours la même suite de nombres, peu importe quel thread le rend et quand.

Bonus énorme : l'image devient déterministe, identique au bit près quel que soit le nombre de threads. C'est ce qui permettra de vérifier que la BVH ne change rien à l'image.

### Étape 1 : une bande par thread

La version la plus simple : 10 threads, l'image coupée en 10 bandes horizontales, chacun la sienne. Le morceau, ici, c'est la ligne : chaque ligne a son propre générateur, de graine `seed + j`.

Les réglages du rendu gagnent une seule valeur, le nombre de threads. Fichier `src/render/renderer.h` :

```cpp [src/render/renderer.h] id=s04-renderer-bands-h
#pragma once

#include <cstdint>

#include "camera/camera.h"
#include "image/image.h"
#include "integrator/integrator.h"
#include "scene/hittable.h"

namespace r3d {

struct RenderSettings {
    int samplesPerPixel = 10;
    int threadCount = 0;
    std::uint64_t seed = 42;
};

Image render(const Camera& camera,
             const Hittable& world,
             const Integrator& integrator,
             const RenderSettings& settings);

}  // namespace r3d
```

Le jour 2 a déjà fait le gros du travail : le renderer ne sait pas comment la lumière est calculée, il demande `integrator.radiance` pour chaque échantillon. Il n'y a donc ni `rayColor` ni ciel à toucher ici, seulement la boucle des pixels. Elle est coupée en deux : `renderRows` rend une bande, `render` distribue les bandes, lance un thread par bande et attend que tous aient fini. Fichier `src/render/renderer.cc` :

```cpp [src/render/renderer.cc] id=s04-renderer-bands-cc
#include "render/renderer.h"

#include <algorithm>
#include <thread>
#include <vector>

#include "math/rng.h"

namespace r3d {

namespace {

void renderRows(const Camera& camera,
                const Hittable& world,
                const Integrator& integrator,
                const RenderSettings& settings,
                int firstRow,
                int lastRow,
                Image& image) {
    const int samples = settings.samplesPerPixel;
    const double sampleScale = 1.0 / samples;

    for (int j = firstRow; j < lastRow; ++j) {
        // One generator per row: the image does not depend on
        // which thread renders the row.
        Rng rng(
            settings.seed + static_cast<std::uint64_t>(j));
        for (int i = 0; i < image.width(); ++i) {
            Color sum{0.0, 0.0, 0.0};
            for (int s = 0; s < samples; ++s) {
                const Ray ray = camera.sampleRay(i, j, rng);
                sum = sum + integrator.radiance(
                    ray, world, rng);
            }
            image.setPixel(i, j, sampleScale * sum);
        }
    }
}

int resolveThreadCount(int requested) {
    if (requested > 0) {
        return requested;
    }
    const unsigned int hardwareThreads =
        std::thread::hardware_concurrency();
    if (hardwareThreads == 0) {
        return 1;
    }
    return static_cast<int>(hardwareThreads);
}

}  // namespace

Image render(const Camera& camera,
             const Hittable& world,
             const Integrator& integrator,
             const RenderSettings& settings) {
    Image image(camera.imageWidth(), camera.imageHeight());
    const int threadCount =
        resolveThreadCount(settings.threadCount);
    // Rounded up, so the last rows are not left out when the
    // height does not divide evenly.
    const int rowsPerBand =
        (image.height() + threadCount - 1) / threadCount;

    std::vector<std::thread> threads;
    for (int band = 0; band < threadCount; ++band) {
        const int firstRow = band * rowsPerBand;
        const int lastRow =
            std::min(firstRow + rowsPerBand, image.height());
        threads.push_back(std::thread(
            [&camera, &world, &integrator, &settings,
             &image, firstRow, lastRow]() {
                renderRows(camera, world, integrator,
                           settings, firstRow, lastRow,
                           image);
            }));
    }

    for (std::thread& thread : threads) {
        thread.join();
    }
    return image;
}

}  // namespace r3d
```

Quatre choses à retenir de cette version :

- **Les threads lisent les variables de `render` sans copie, et c'est sûr** : `camera`, `world`, `integrator` et `image` vivent dans `render` (ou chez son appelant), et `render` ne retourne qu'après avoir attendu chaque thread. Un thread jamais attendu arrête tout le programme : on attend toujours, avant que les données qu'il lit ne disparaissent.
- **La taille d'une bande est arrondie au supérieur** : avec 225 lignes et 10 threads, 23 lignes par bande, la dernière n'en a que 18. Sans l'arrondi, les dernières lignes ne seraient rendues par personne.
- **Le système peut ne pas connaître son nombre de cœurs** : la norme autorise la réponse 0. D'où le repli à un thread.
- **La progression ligne par ligne disparaît** : dix threads qui écrivent dans `std::clog` en même temps mélangeraient leurs lignes. Elle revient à l'étape suivante.

`main.cc` ne change pas : `render` a gardé sa signature, et l'intégrateur qu'on lui passe n'a pas bougé. Ajoute `find_package(Threads)` comme en section 01, recompile, et regarde le moniteur d'activité : dix cœurs au travail. Sur la scène de la section 03 (968 triangles, 400 × 225, 16 échantillons, sans BVH, médiane de trois), le rendu passe de **11,1 s** sur un cœur à **1,83 s** sur dix threads.

Six fois plus vite, pas dix. Une partie de l'écart vient du découpage lui-même.

### Étape 2 (optimisation) : des tuiles à la demande

**Pourquoi.** Tous les pixels ne coûtent pas pareil. Un pixel de ciel, c'est un rayon qui ne touche rien. Un pixel sur un objet en verre, c'est un rayon qui rebondit, se réfracte, rebondit encore, pour chaque échantillon. Le thread qui hérite de la bande du ciel finit en premier et attend les bras croisés. Le temps total, c'est celui du thread le plus malchanceux. Sur la scène de benchmark de la section 05 (Suzanne subdivisée, une sphère de verre, une de métal, sans BVH) en 600 pixels de large et 4 échantillons, les bandes mettent **18,1 s**.

**Ce qui change.** On découpe l'image en beaucoup de petites tuiles (32 × 32 pixels), et on laisse chaque thread **piocher** la suivante quand il a fini la sienne. Les threads rapides prennent plus de tuiles, les lents moins, et tout le monde finit à peu près en même temps. Le générateur passe de la ligne à la tuile : graine `seed + indexDeLaTuile`.

La règle de l'image tient toujours : une tuile n'est rendue que par un seul thread, donc chaque pixel n'a toujours qu'un seul peintre. Les tuiles ne se chevauchent pas, il n'y a rien à protéger.

::devlog-figure{n="03" caption="Instantané d'un rendu à 4 threads. Le gris indique le coût de chaque tuile : les threads tombés sur l'objet cher ont fini moins de tuiles, mais personne n'attend. Le compteur donne la prochaine tuile à piocher."}
  :::schema-tiles
  :::
::

### Un distributeur de tickets

Pour piocher, il faut un distributeur partagé : un entier « prochaine tuile à traiter ». Et cette fois, tout le monde écrit dedans.

Si deux threads lisent `next = 12` en même temps, puis écrivent tous les deux `13`, la tuile 12 est rendue deux fois et une autre jamais. C'est encore une course aux données. Le problème tient en un mot : lire, puis écrire, ce sont deux gestes, et un autre thread peut se glisser entre les deux.

La solution, c'est le distributeur de tickets du rayon boucherie. Tu tires, tu as un numéro, le distributeur avance d'un cran. Deux clients qui tirent au même instant n'ont jamais le même numéro, parce que tirer et avancer ne font qu'un seul geste.

En C++, ce distributeur est un entier **atomique**. Le processeur sait lire une valeur et lui ajouter un en une seule opération indivisible : aucun autre thread ne peut s'intercaler. Chaque thread reçoit un numéro différent, garanti.

Et personne n'attend. Un verrou, c'est une clé unique : celui qui la tient travaille, les autres patientent devant la porte. L'atomique n'a pas de porte. Pas de file de tâches, pas de verrou, juste un compteur.

::devlog-formula{label="La boucle de chaque worker"}
`tant que vrai :`

`    i = next.fetch_add(1)`

`    si i ≥ nombreDeTuiles : sortir`

`    rendre la tuile i (écrire uniquement ses propres pixels)`
::

### Compter les rayons : qui peut les voir ?

La section suivante aura besoin du nombre de rayons lancés, rebonds compris. Première question : où le compter ?

Le premier réflexe serait le renderer, puisque c'est lui qui lance les rayons. Mais il n'en voit qu'une partie. Pour chaque échantillon, il appelle `integrator.radiance(ray, world, rng)` une fois et reçoit une couleur. Le rayon a peut-être rebondi huit fois dans le verre avant de produire cette couleur : le renderer n'en sait rien, et c'est voulu, c'est exactement la séparation du jour 2. Compter dans le renderer, ce serait compter un rayon par échantillon, faux dès le premier rebond.

Le seul endroit qui voit chaque rayon, c'est l'intégrateur : `PathIntegrator::trace` est appelée une fois par rayon, rebond compris. Le compteur doit donc entrer dans l'intégrateur, et en ressortir jusqu'au renderer.

Deuxième question : quel genre de compteur ? Pas un atomique partagé, même s'il marche si bien pour les tuiles. On pioche une tuile quelques centaines de fois par rendu, mais on lance des millions de rayons. Chaque cœur garde près de lui une copie de la mémoire qu'il utilise. Quand un cœur modifie le compteur, les copies des neuf autres deviennent fausses et doivent être rechargées. Un atomique incrémenté à chaque rayon par dix threads, c'est cette copie qui fait des allers-retours entre les cœurs des millions de fois par seconde : la mesure ralentirait ce qu'elle mesure.

On reprend donc la règle de l'image : chacun ses cases. Chaque tuile a son propre compteur, prêté à l'intégrateur par référence, puis chaque thread additionne les compteurs de ses tuiles et dépose son total à la fin.

### Changer une interface, c'est changer toutes ses implémentations

Pour prêter ce compteur à l'intégrateur, il faut un paramètre de plus à `radiance`. Et `radiance` n'est pas une fonction quelconque : c'est la méthode virtuelle pure de l'interface `Integrator`. On l'emballe dans une petite structure, `TraceStats`, rangée à côté de l'interface. Elle ne contient qu'un champ aujourd'hui ; si on veut un jour compter autre chose (les tests d'intersection, par exemple), on ajoutera un champ à la structure, sans retoucher une seule signature. Fichier `src/integrator/integrator.h` :

```cpp [src/integrator/integrator.h] id=s04-integrator-h
#pragma once

#include <cstdint>

#include "math/ray.h"
#include "math/rng.h"
#include "math/vec3.h"
#include "scene/hittable.h"

namespace r3d {

struct TraceStats {
    std::uint64_t rayCount = 0;
};

class Integrator {
public:
    virtual ~Integrator() = default;
    virtual Color radiance(const Ray& ray,
                           const Hittable& world,
                           Rng& rng,
                           TraceStats& stats) const = 0;
};

}  // namespace r3d
```

Voilà le prix d'une interface. Cette ligne en plus dans `Integrator` oblige à modifier **toutes** ses implémentations : `NormalsIntegrator` et `PathIntegrator`, leur header et leur `.cc`. Le compilateur ne laisse rien passer : une implémentation oubliée garde l'ancienne signature, son `override` ne remplace plus rien, et la compilation s'arrête sur « marked 'override', but does not override ». C'est rassurant, mais ça dit aussi pourquoi on garde une interface petite et stable : avec deux implémentations, c'est quatre fichiers ; avec dix, ce serait vingt. Chaque méthode ajoutée à une interface se paie autant de fois qu'elle a d'implémentations.

Dans `PathIntegrator`, la déclaration de `radiance` et celle de `trace` gagnent le même paramètre. Fichier `src/integrator/path.h` :

```cpp [src/integrator/path.h] id=s04-path-h
#pragma once

#include "integrator/integrator.h"

namespace r3d {

class PathIntegrator final : public Integrator {
public:
    explicit PathIntegrator(int maxDepth);

    Color radiance(const Ray& ray,
                   const Hittable& world,
                   Rng& rng,
                   TraceStats& stats) const override;

private:
    Color trace(const Ray& ray,
                const Hittable& world,
                int depth,
                Rng& rng,
                TraceStats& stats) const;

    int maxDepth_;
};

}  // namespace r3d
```

Le compteur avance dans `trace`, une fois par rayon effectivement lancé, et suit chaque rebond dans l'appel récursif. Fichier `src/integrator/path.cc` :

```cpp [src/integrator/path.cc] id=s04-path-cc
#include "integrator/path.h"

#include <limits>
#include <optional>

#include "integrator/sky.h"

namespace r3d {

PathIntegrator::PathIntegrator(int maxDepth)
    : maxDepth_(maxDepth) {}

Color PathIntegrator::radiance(const Ray& ray,
                               const Hittable& world,
                               Rng& rng,
                               TraceStats& stats) const {
    return trace(ray, world, maxDepth_, rng, stats);
}

Color PathIntegrator::trace(const Ray& ray,
                            const Hittable& world,
                            int depth,
                            Rng& rng,
                            TraceStats& stats) const {
    if (depth <= 0) {
        return Color{0.0, 0.0, 0.0};
    }
    ++stats.rayCount;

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
        trace(scattered->ray, world, depth - 1, rng, stats);
    return scattered->attenuation * incoming;
}

}  // namespace r3d
```

L'intégrateur des normales lance un seul rayon par appel : il compte un, et c'est tout. Dans `src/integrator/normals.h`, la déclaration gagne le même `TraceStats& stats`. Fichier `src/integrator/normals.cc` :

```cpp [src/integrator/normals.cc] id=s04-normals-cc
#include "integrator/normals.h"

#include <limits>
#include <optional>

#include "integrator/sky.h"

namespace r3d {

Color NormalsIntegrator::radiance(const Ray& ray,
                                  const Hittable& world,
                                  Rng&,
                                  TraceStats& stats) const {
    ++stats.rayCount;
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

### Le renderer en tuiles

`render` renvoie maintenant un `RenderResult` : l'image et le nombre de rayons.

Le header décrit les nouvelles pièces : la taille des tuiles dans les réglages, le résultat du rendu, et la tuile elle-même, un rectangle de pixels. `makeTiles` est publique pour être testée seule. Fichier `src/render/renderer.h` :

```cpp [src/render/renderer.h] id=s04-renderer-tiles-h
#pragma once

#include <cstdint>
#include <vector>

#include "camera/camera.h"
#include "image/image.h"
#include "integrator/integrator.h"
#include "scene/hittable.h"

namespace r3d {

struct RenderSettings {
    int samplesPerPixel = 10;
    int threadCount = 0;
    int tileSize = 32;
    std::uint64_t seed = 42;
};

struct RenderResult {
    Image image;
    std::uint64_t rayCount = 0;
};

struct Tile {
    int x0 = 0;
    int y0 = 0;
    int x1 = 0;
    int y1 = 0;
};

std::vector<Tile> makeTiles(int width,
                            int height,
                            int tileSize);

RenderResult render(const Camera& camera,
                    const Hittable& world,
                    const Integrator& integrator,
                    const RenderSettings& settings);

}  // namespace r3d
```

Le renderer remplace la bande par la tuile, et la distribution fixe par le distributeur de tickets. Chaque tuile crée son `TraceStats` et le prête à l'intégrateur. Fichier `src/render/renderer.cc` :

```cpp [src/render/renderer.cc] id=s04-renderer-tiles-cc
#include "render/renderer.h"

#include <algorithm>
#include <atomic>
#include <cstddef>
#include <iostream>
#include <thread>

#include "math/rng.h"

namespace r3d {

namespace {

std::uint64_t renderTile(const Camera& camera,
                         const Hittable& world,
                         const Integrator& integrator,
                         const RenderSettings& settings,
                         const Tile& tile,
                         Image& image,
                         Rng& rng) {
    TraceStats stats;
    const int samples = settings.samplesPerPixel;
    const double sampleScale = 1.0 / samples;

    for (int j = tile.y0; j < tile.y1; ++j) {
        for (int i = tile.x0; i < tile.x1; ++i) {
            Color sum{0.0, 0.0, 0.0};
            for (int s = 0; s < samples; ++s) {
                const Ray ray = camera.sampleRay(i, j, rng);
                sum = sum + integrator.radiance(
                    ray, world, rng, stats);
            }
            image.setPixel(i, j, sampleScale * sum);
        }
    }
    return stats.rayCount;
}

int resolveThreadCount(int requested) {
    if (requested > 0) {
        return requested;
    }
    const unsigned int hardwareThreads =
        std::thread::hardware_concurrency();
    if (hardwareThreads == 0) {
        return 1;
    }
    return static_cast<int>(hardwareThreads);
}

}  // namespace

std::vector<Tile> makeTiles(int width,
                            int height,
                            int tileSize) {
    std::vector<Tile> tiles;
    for (int y = 0; y < height; y += tileSize) {
        for (int x = 0; x < width; x += tileSize) {
            Tile tile;
            tile.x0 = x;
            tile.y0 = y;
            tile.x1 = std::min(x + tileSize, width);
            tile.y1 = std::min(y + tileSize, height);
            tiles.push_back(tile);
        }
    }
    return tiles;
}

RenderResult render(const Camera& camera,
                    const Hittable& world,
                    const Integrator& integrator,
                    const RenderSettings& settings) {
    RenderResult result{Image(
        camera.imageWidth(), camera.imageHeight()), 0};
    const std::vector<Tile> tiles = makeTiles(
        result.image.width(), result.image.height(),
        settings.tileSize);
    const int threadCount =
        resolveThreadCount(settings.threadCount);

    std::atomic<std::size_t> nextTile{0};
    std::atomic<std::size_t> tilesDone{0};
    std::vector<std::uint64_t> rayCounts(threadCount, 0);

    const auto worker = [&](int threadIndex) {
        std::uint64_t localRayCount = 0;
        while (true) {
            const std::size_t tileIndex =
                nextTile.fetch_add(1);
            if (tileIndex >= tiles.size()) {
                break;
            }
            // Seeding from the tile index makes the image
            // independent of the thread count.
            Rng rng(settings.seed + tileIndex);
            localRayCount += renderTile(
                camera, world, integrator, settings,
                tiles[tileIndex], result.image, rng);

            const std::size_t done =
                tilesDone.fetch_add(1) + 1;
            // A single thread reports progress, otherwise the
            // lines interleave.
            if (threadIndex == 0) {
                std::clog << "\rTuiles : " << done << " / "
                    << tiles.size() << ' ' << std::flush;
            }
        }
        rayCounts[threadIndex] = localRayCount;
    };

    std::vector<std::thread> threads;
    for (int threadIndex = 0; threadIndex < threadCount;
         ++threadIndex) {
        threads.push_back(std::thread(worker, threadIndex));
    }
    for (std::thread& thread : threads) {
        thread.join();
    }
    std::clog << "\rTuiles : " << tiles.size() << " / "
        << tiles.size() << '\n';

    for (const std::uint64_t count : rayCounts) {
        result.rayCount += count;
    }
    return result;
}

}  // namespace r3d
```

Deux choses à retenir :

- **Chaque thread écrit son compteur de rayons dans sa propre case, une fois, à la fin.** Pas de partage pendant le rendu, pas d'atomique : c'est encore la règle « chacun ses cases ». Le `TraceStats` d'une tuile vit sur la pile du thread qui la rend, l'intégrateur l'incrémente sans savoir qu'il existe d'autres threads.
- **La progression est affichée par un seul thread**, à chaque tuile qu'il termine. Le nombre de tuiles finies est atomique parce que tous les threads l'incrémentent, mais un seul écrit dans `std::clog` : les lignes ne s'entremêlent pas.

**Avant / après.** Même scène de benchmark, 600 pixels de large, 4 échantillons, sans BVH, médiane de trois : **18,1 s** avec les bandes, **13,7 s** avec les tuiles, 24 % de temps en moins. En 200 pixels de large, l'écart tombe à 6 % (1,88 s contre 1,76 s) : avec onze lignes par bande, les bandes sont déjà assez fines pour s'équilibrer. Le découpage dynamique paie quand les zones chères sont grosses par rapport aux morceaux distribués.

Dans `main.cc`, seul l'appel change : `render` renvoie maintenant un `RenderResult`, et c'est son image qu'on écrit.

```cpp [src/main.cc] id=s04-main-call
        const r3d::RenderResult result = r3d::render(
            camera, world, integrator, renderSettings);
        r3d::writePpm(std::cout, result.image);
```

Les deux tests du renderer vérifient le découpage (chaque pixel couvert exactement une fois, y compris les tuiles incomplètes du bord) et la promesse de déterminisme : même image et même nombre de rayons à 1 et à 4 threads, comparés avec `==` cette fois, parce qu'on attend une égalité au bit près. Le test rend avec un vrai `PathIntegrator` : ce sont ses rebonds qui tirent des nombres au hasard, et donc eux qu'on veut voir identiques. Fichier `tests/renderer_test.cc` :

```cpp [tests/renderer_test.cc] id=s04-renderer-test
#include <catch2/catch_test_macros.hpp>

#include <memory>

#include "geometry/sphere.h"
#include "integrator/path.h"
#include "material/material.h"
#include "render/renderer.h"
#include "scene/hittable_list.h"
#include "scene/primitive.h"

TEST_CASE(
    "tiles cover every pixel exactly once", "[renderer]") {
    const int width = 70;
    const int height = 45;
    int covered = 0;
    const std::vector<r3d::Tile> tiles =
        r3d::makeTiles(width, height, 32);
    for (const r3d::Tile& tile : tiles) {
        REQUIRE(tile.x1 <= width);
        REQUIRE(tile.y1 <= height);
        covered += (tile.x1 - tile.x0) * (tile.y1 - tile.y0);
    }
    REQUIRE(covered == width * height);
}

TEST_CASE(
    "the image does not depend on the thread count",
    "[renderer]") {
    r3d::HittableList world;
    const auto grey = std::make_shared<r3d::Lambertian>(
        r3d::Color{0.5, 0.5, 0.5});
    const auto ball = std::make_shared<r3d::Sphere>(
        r3d::Point3{0, 0, -1}, 0.5);
    world.add(std::make_shared<r3d::Primitive>(ball, grey));

    r3d::CameraSettings cameraSettings;
    cameraSettings.imageWidth = 64;
    const r3d::Camera camera(cameraSettings);

    const r3d::PathIntegrator integrator(10);

    r3d::RenderSettings settings;
    settings.samplesPerPixel = 4;
    settings.tileSize = 16;

    settings.threadCount = 1;
    const r3d::RenderResult single =
        r3d::render(camera, world, integrator, settings);
    settings.threadCount = 4;
    const r3d::RenderResult multi =
        r3d::render(camera, world, integrator, settings);

    REQUIRE(single.rayCount == multi.rayCount);
    for (int y = 0; y < single.image.height(); ++y) {
        for (int x = 0; x < single.image.width(); ++x) {
            const r3d::Color a = single.image.pixel(x, y);
            const r3d::Color b = multi.image.pixel(x, y);
            REQUIRE(a.x == b.x);
            REQUIRE(a.y == b.y);
            REQUIRE(a.z == b.z);
        }
    }
}
```

::devlog-section{num="05" kicker="MESURER" title="On ne s'améliore pas sur ce qu'on ne mesure pas."}
::

### Mesurer avant d'optimiser

Tentation du moment : réécrire `Vec3` avec des instructions SIMD, parce que ça a l'air rapide. Mauvaise idée tant que je ne sais pas où part le temps.

Optimiser sans mesurer, c'est comme régler un moteur à l'oreille. On a l'impression d'avancer, on ne sait jamais si on a gagné ou perdu. La règle est simple : une scène de référence, un chiffre de référence, et chaque changement est jugé sur ce chiffre.

### Un chronomètre, pas une horloge murale

Pour mesurer un rendu, il faut un chronomètre : on le déclenche, on l'arrête, on lit l'écart. Une horloge murale ne convient pas. Elle donne l'heure, et l'heure peut sauter : si le système se resynchronise par le réseau pendant le rendu, l'écart mesuré peut même devenir négatif.

Le C++ fournit les deux. `system_clock` suit l'heure murale. `steady_clock` est garantie monotone : elle n'avance que dans un sens, à vitesse constante. C'est elle qu'on prend.

Le type de la durée porte son unité. On ne peut pas confondre des millisecondes et des secondes par accident : le compilateur sait laquelle on manipule.

### La bonne métrique : rayons par seconde

Le temps total dépend de la résolution, du nombre d'échantillons et de la scène. Doubler la largeur de l'image double le temps, sans que le raytracer soit devenu plus lent. Pour comparer deux versions ou deux scènes, on ramène tout à un débit.

Pour mémoire :

::devlog-formula{label="Débit"}
$$
\text{Mrays/s} = \frac{\text{rayons lancés}}{\text{secondes} \times 10^6}
$$
::

« Rayons lancés » inclut les rebonds, pas seulement les rayons primaires : c'est le `rayCount` que l'intégrateur incrémente depuis la section précédente.

### Une ligne de commande pour comparer

Pour mesurer, il faut pouvoir changer un paramètre sans recompiler : le nombre de threads, la résolution, les échantillons, le modèle. Une boucle sur les arguments du programme suffit, pas besoin de bibliothèque.

La scène gagne deux sphères, une de verre et une de métal, pour que le benchmark contienne les trois matériaux. Comme les triangles de la section 03, chaque sphère est une forme pure posée avec son matériau par `place`. La fonction qui construit la scène renvoie une petite structure `LoadedScene` : le monde, et le nombre de triangles pour l'affichage. Elle ne s'appelle pas `Scene` exprès : ce nom est réservé au futur type du dossier `scene/`, qui portera le monde, le fond et plus tard les lumières. Ici, c'est juste ce que `main` a chargé.

Le monde n'est plus déclaré comme une liste mais comme un `HittablePtr`, un pointeur vers un `Hittable` quelconque. En section 06, ce sera autre chose qu'une liste, et `main` n'aura pas à changer. Le nombre de rebonds, lui, se règle sur l'intégrateur : `PathIntegrator(10)`.

Le chronomètre n'entoure **que** le rendu. Le chargement du fichier et l'écriture de l'image n'ont rien à voir avec la vitesse du raytracer : ils fausseraient la comparaison.

Voici `src/main.cc` à cette étape : lire les options, construire la scène, chronométrer le rendu.

```cpp [src/main.cc] id=s05-main-cc
#include <chrono>
#include <cstddef>
#include <cstdlib>
#include <exception>
#include <iostream>
#include <memory>
#include <string>
#include <utility>
#include <vector>

#include "camera/camera.h"
#include "geometry/sphere.h"
#include "integrator/path.h"
#include "io/obj.h"
#include "io/ppm.h"
#include "material/material.h"
#include "render/renderer.h"
#include "scene/hittable_list.h"
#include "scene/primitive.h"

namespace {

struct Options {
    std::string modelPath = "assets/suzanne.obj";
    int imageWidth = 600;
    int samplesPerPixel = 64;
    int threadCount = 0;
};

struct LoadedScene {
    r3d::HittablePtr world;
    std::size_t triangleCount = 0;
};

Options parseOptions(int argc, char** argv) {
    Options options;
    for (int i = 1; i < argc; ++i) {
        const std::string arg = argv[i];
        const bool hasValue = i + 1 < argc;
        if (arg == "--threads" && hasValue) {
            options.threadCount = std::atoi(argv[i + 1]);
            ++i;
        } else if (arg == "--spp" && hasValue) {
            options.samplesPerPixel = std::atoi(argv[i + 1]);
            ++i;
        } else if (arg == "--width" && hasValue) {
            options.imageWidth = std::atoi(argv[i + 1]);
            ++i;
        } else {
            options.modelPath = arg;
        }
    }
    return options;
}

r3d::HittablePtr place(
        std::shared_ptr<const r3d::Shape> shape,
        std::shared_ptr<const r3d::Material> material) {
    return std::make_shared<r3d::Primitive>(
        std::move(shape), std::move(material));
}

LoadedScene buildScene(const Options& options) {
    const auto clay = std::make_shared<r3d::Lambertian>(
        r3d::Color{0.8, 0.35, 0.25});
    const auto ground = std::make_shared<r3d::Lambertian>(
        r3d::Color{0.5, 0.5, 0.5});
    const auto glass = std::make_shared<r3d::Dielectric>(1.5);
    const auto steel = std::make_shared<r3d::Metal>(
        r3d::Color{0.8, 0.8, 0.85}, 0.05);

    const r3d::ObjMesh mesh = r3d::loadObj(options.modelPath);
    std::vector<r3d::HittablePtr> objects;
    for (const auto& triangle : r3d::makeTriangles(mesh)) {
        objects.push_back(place(triangle, clay));
    }
    const std::size_t triangleCount = objects.size();

    objects.push_back(place(std::make_shared<r3d::Sphere>(
        r3d::Point3{0, -1000.98, 0}, 1000), ground));
    objects.push_back(place(std::make_shared<r3d::Sphere>(
        r3d::Point3{-2.4, -0.38, 0.6}, 0.6), glass));
    objects.push_back(place(std::make_shared<r3d::Sphere>(
        r3d::Point3{2.4, -0.38, 0.4}, 0.6), steel));

    const auto list = std::make_shared<r3d::HittableList>();
    for (const r3d::HittablePtr& object : objects) {
        list->add(object);
    }
    return LoadedScene{list, triangleCount};
}

}  // namespace

int main(int argc, char** argv) {
    try {
        const Options options = parseOptions(argc, argv);
        const LoadedScene scene = buildScene(options);

        r3d::CameraSettings cameraSettings;
        cameraSettings.imageWidth = options.imageWidth;
        cameraSettings.verticalFov = 35.0;
        cameraSettings.lookFrom = r3d::Point3{0, 0.8, 5.5};
        cameraSettings.lookAt = r3d::Point3{0, -0.1, 0};
        const r3d::Camera camera(cameraSettings);

        const r3d::PathIntegrator integrator(10);

        r3d::RenderSettings renderSettings;
        renderSettings.samplesPerPixel =
            options.samplesPerPixel;
        renderSettings.threadCount = options.threadCount;

        const std::chrono::steady_clock::time_point start =
            std::chrono::steady_clock::now();
        const r3d::RenderResult result = r3d::render(
            camera, *scene.world, integrator, renderSettings);
        const std::chrono::steady_clock::time_point end =
            std::chrono::steady_clock::now();

        const std::chrono::duration<double> elapsed =
            end - start;
        const double seconds = elapsed.count();
        const double rays =
            static_cast<double>(result.rayCount);
        const double megaRaysPerSecond = rays / seconds / 1e6;

        std::clog << scene.triangleCount << " triangles\n";
        std::clog << seconds << " s, " << megaRaysPerSecond
            << " Mrays/s\n";

        r3d::writePpm(std::cout, result.image);
        return EXIT_SUCCESS;
    } catch (const std::exception& error) {
        std::cerr << "Erreur : " << error.what() << '\n';
        return EXIT_FAILURE;
    }
}
```

### Debug contre Release

C'est le premier gain, et le plus gros, pour zéro ligne de code.

En Debug, le compilateur traduit le code tel qu'il est écrit, pour que le débogueur puisse suivre chaque ligne. Chaque petit opérateur de `Vec3` reste un vrai appel de fonction, chaque variable fait un aller-retour en mémoire. En Release, il réorganise tout : il colle les petites fonctions là où on les appelle, traite plusieurs nombres d'un coup, garde les valeurs dans les registres du processeur.

Le dépôt garde Debug par défaut : c'est le bon mode pour les tests et le débogueur. La version optimisée se construit dans un dossier à part, et les deux coexistent.

Trois commandes : configurer un second dossier de build en Release, compiler, lancer le banc d'essai en jetant l'image.

```bash id=s05-release
cmake -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
./build-release/r3d --width 200 --spp 4 --threads 1 > /dev/null
```

Deux nuances. Les générateurs multi-configuration (Visual Studio, Xcode) ignorent le type de build donné à la configuration : on le choisit à la compilation, avec `cmake --build build --config Release`. Et `RelWithDebInfo` (`-O2 -g`) est le bon compromis pour profiler : optimisé, mais avec les symboles qui permettent de retrouver les noms de fonctions. `-march=native` peut encore grappiller quelques pourcents, au prix d'un binaire qui ne tourne que sur des processeurs comme le tien.

### Une scène de benchmark

Un chiffre n'a de sens que s'il est reproductible :

- **scène figée** dans le code, jamais aléatoire ;
- **résolution, échantillons par pixel, profondeur max** fixes ;
- **seed fixe**, d'où l'intérêt du générateur par tuile ;
- **trois mesures, on garde la médiane** : la première est souvent plus lente (caches froids, fréquence CPU qui monte) ;
- sur portable, branché sur secteur, rien d'autre de lourd qui tourne.

Notre référence : Suzanne subdivisée (15 744 triangles), 200 × 112 pixels, 4 échantillons, profondeur 10. Petite, pour que la version la plus lente reste mesurable. Ça fait environ 188 000 rayons. Les premiers chiffres, médiane de trois :

| Build | Threads | Temps | Mrays/s |
|---|---|---|---|
| Debug | 1 | 126,9 s | 0,0015 |
| Release | 1 | 9,37 s | 0,020 |
| Release | 10 | 1,47 s | 0,128 |

Release : **×13,5**. Les threads : **×6,4** sur 10 cœurs. Pas ×10, parce que le M1 Max a 8 cœurs performance et 2 cœurs efficacité, plus lents, et qu'à la fin du rendu les derniers threads finissent leur tuile pendant que les autres n'ont plus rien à piocher.

### Où part le temps

Et pourtant : 1,5 seconde pour une image de 200 pixels de large, c'est catastrophique.

L'outil qui répond à « où part le temps ? », c'est le profileur : `perf` sous Linux, Instruments sous macOS. Il interrompt le programme des milliers de fois par seconde, note quelle fonction tournait à cet instant, et fait le compte. La fonction qui revient le plus souvent est celle qui mange le temps.

Ici, il le dirait en une seconde, mais le calcul suffit : chaque rayon fait 15 744 tests Möller–Trumbore, et presque tous ratent. Le problème n'est pas la vitesse d'un test. C'est leur nombre.

::devlog-section{num="06" kicker="BVH" title="Arrêter de tester tous les triangles."}
::

### Le problème en O(n)

Pour l'instant, la scène est une liste. Un rayon la parcourt en entier et garde l'impact le plus proche. Avec dix sphères, aucun souci. Avec Suzanne, chaque rayon fait 15 744 tests.

Ordre de grandeur : une image 600 × 337, 64 échantillons, quelques rebonds, c'est autour de 27 millions de rayons. Fois 15 744 triangles : plus de quatre cents milliards de tests. Le multithreading a divisé par six. Il faut diviser par cent, au moins.

C'est la dernière optimisation de la journée, et la seule qui change l'algorithme plutôt que la façon de l'exécuter. Le point de départ, c'est la version qui marche : la liste, testée objet par objet. Le chiffre à battre : **9,37 s** en Release sur un thread, sur le banc d'essai de la section 05.

### Si le rayon rate la boîte, il rate tout ce qu'elle contient

Imagine Suzanne rangée dans un carton. Un rayon qui passe à côté du carton passe forcément à côté de Suzanne : inutile de regarder un seul de ses triangles. Un seul test, contre une boîte, en remplace 15 744.

C'est l'observation qui sauve tout : un rayon ne traverse qu'une toute petite partie de la scène. Le reste, il faut juste pouvoir l'écarter vite.

### La boîte : AABB

On utilise des boîtes alignées sur les axes (*Axis-Aligned Bounding Box*, AABB). Une telle boîte se décrit par deux coins opposés, `min` et `max`, et ne tourne jamais. Ça a l'air limitant. C'est justement ce qui rend son test d'intersection ridiculement rapide.

Une boîte, c'est six nombres et un calcul : aucune idée de matériau, de scène ou de rayon qui rebondit. Elle va donc dans `math/`, à côté de `Vec3` et `Interval`, tout en bas du graphe. Tout le monde au-dessus pourra s'en servir.

### Trois paires de murs

Regarde la boîte comme trois paires de murs parallèles : gauche et droite, sol et plafond, avant et arrière. Chaque paire délimite une tranche d'espace, qu'on appelle une **dalle** (*slab*).

Le rayon avance dans le temps $t$. Il entre dans la tranche gauche-droite à un instant, il en ressort à un autre. Pareil pour les deux autres tranches. Il est dans la boîte seulement quand il est dans les trois tranches **à la fois**.

D'où le test. On cherche le dernier mur d'entrée franchi et le premier mur de sortie franchi. Si le rayon sort d'une tranche avant d'être entré dans une autre, les trois fenêtres de temps ne se recouvrent jamais : la boîte est ratée.

::devlog-figure{n="04" caption="En 2D, deux dalles suffisent. Trait plein : intervalle dans la dalle x ; pointillés : dalle y ; orange : leur chevauchement, la traversée de la boîte. Le rayon du bas sort de la dalle x avant d'entrer dans la dalle y : raté."}
  :::schema-slab
  :::
::

On démarre avec la fenêtre du rayon lui-même, de $t_{\min}$ à $t_{\max}$. Une boîte entièrement derrière la caméra, ou plus loin que l'impact le plus proche déjà trouvé, est donc rejetée par le même test, sans cas particulier.

Pour mémoire, la formule, axe par axe :

::devlog-formula{label="Slab test, pour chaque axe a ∈ {x, y, z}"}
$$
t_0 = \frac{\text{min}_a - O_a}{D_a}, \qquad t_1 = \frac{\text{max}_a - O_a}{D_a} \qquad (D_a < 0 \Rightarrow \text{échanger } t_0, t_1)
$$

$$
t_{\text{entrée}} \leftarrow \max(t_{\text{entrée}}, t_0), \qquad t_{\text{sortie}} \leftarrow \min(t_{\text{sortie}}, t_1)
$$

$$
t_{\text{sortie}} \le t_{\text{entrée}} \Rightarrow \text{raté}
$$
::

L'échange de $t_0$ et $t_1$ : si le rayon va vers les $x$ négatifs, il entre par le mur `max` et sort par le mur `min`.

Un rayon parallèle à une paire de murs ne la traverse jamais : $D_a$ vaut zéro. La division flottante donne alors $\pm\infty$, et c'est exactement ce qu'il faut : le rayon est entre ces deux murs pour tout $t$, ou jamais. Reste un cas pathologique, l'origine pile sur un mur ($0 \times \infty = \text{NaN}$). Le `max` ignore alors cette dalle, et la boîte est considérée comme touchée. Un faux positif ne coûte qu'un test de plus, jamais une image fausse.

Pour boucler sur les trois axes, il faut lire la composante $x$, $y$ ou $z$ d'un vecteur à partir d'un numéro d'axe. Cette petite fonction rejoint les autres fonctions libres de `src/math/vec3.h` :

```cpp [src/math/vec3.h] id=s06-axis-value
inline double axisValue(const Vec3& v, int axis) {
    if (axis == 0) {
        return v.x;
    }
    if (axis == 1) {
        return v.y;
    }
    return v.z;
}
```

La classe `Aabb`, déclarée dans `src/math/aabb.h` : deux coins, un centre, l'axe le plus long et le test du rayon.

```cpp [src/math/aabb.h] id=s06-aabb-h
#pragma once

#include "math/interval.h"
#include "math/ray.h"
#include "math/vec3.h"

namespace r3d {

class Aabb {
public:
    Aabb();
    Aabb(const Point3& a, const Point3& b);

    static Aabb surrounding(const Aabb& a, const Aabb& b);

    Point3 min() const { return min_; }
    Point3 max() const { return max_; }
    Point3 centroid() const { return 0.5 * (min_ + max_); }
    int longestAxis() const;

    bool hit(const Ray& ray, Interval rayT) const;

private:
    Point3 min_;
    Point3 max_;
};

}  // namespace r3d
```

### La boîte vide et la boîte plate

La boîte par défaut est **vide** : `min` à $+\infty$, `max` à $-\infty$. Une boîte retournée, qui ne contient rien. Englober une boîte vide et une boîte $B$ redonne $B$, comme ajouter zéro à un nombre. On peut donc partir d'une boîte vide et y ajouter les objets un par un, sans cas particulier pour le premier.

À l'autre extrême, **la boîte plate**. Un triangle parfaitement aligné sur un axe, un sol ou un mur, a une boîte d'épaisseur nulle. Sur elle, le slab test devient numériquement fragile : les deux murs d'une paire sont confondus. On lui donne une épaisseur minimale de `1e-4`.

On pourrait aussi précalculer $1 / \mathbf{D}$ une fois par rayon, plutôt qu'à chaque boîte. C'est une optimisation classique, mais elle change `Ray` pour tout le monde : je la garde pour le jour où le profileur la réclame.

Le fichier `src/math/aabb.cc` construit les boîtes, les fusionne et fait le slab test :

```cpp [src/math/aabb.cc] id=s06-aabb-cc
#include "math/aabb.h"

#include <algorithm>
#include <limits>
#include <utility>

namespace r3d {

namespace {

const double MIN_THICKNESS = 1e-4;

void padAxis(double& low, double& high) {
    if (high - low < MIN_THICKNESS) {
        low = low - MIN_THICKNESS / 2;
        high = high + MIN_THICKNESS / 2;
    }
}

}  // namespace

Aabb::Aabb() {
    // An empty box: surrounding(empty, b) gives back b, so
    // boxes can be grown from nothing.
    const double infinity =
        std::numeric_limits<double>::infinity();
    min_ = Point3{infinity, infinity, infinity};
    max_ = Point3{-infinity, -infinity, -infinity};
}

Aabb::Aabb(const Point3& a, const Point3& b) {
    min_ = Point3{std::min(a.x, b.x),
                  std::min(a.y, b.y),
                  std::min(a.z, b.z)};
    max_ = Point3{std::max(a.x, b.x),
                  std::max(a.y, b.y),
                  std::max(a.z, b.z)};
    padAxis(min_.x, max_.x);
    padAxis(min_.y, max_.y);
    padAxis(min_.z, max_.z);
}

Aabb Aabb::surrounding(const Aabb& a, const Aabb& b) {
    Aabb box;
    box.min_ = Point3{std::min(a.min_.x, b.min_.x),
                      std::min(a.min_.y, b.min_.y),
                      std::min(a.min_.z, b.min_.z)};
    box.max_ = Point3{std::max(a.max_.x, b.max_.x),
                      std::max(a.max_.y, b.max_.y),
                      std::max(a.max_.z, b.max_.z)};
    return box;
}

int Aabb::longestAxis() const {
    const Vec3 extent = max_ - min_;
    if (extent.x > extent.y && extent.x > extent.z) {
        return 0;
    }
    if (extent.y > extent.z) {
        return 1;
    }
    return 2;
}

bool Aabb::hit(const Ray& ray, Interval rayT) const {
    for (int axis = 0; axis < 3; ++axis) {
        const double origin = axisValue(ray.origin(), axis);
        const double inverseDirection =
            1.0 / axisValue(ray.direction(), axis);

        const double low = axisValue(min_, axis);
        const double high = axisValue(max_, axis);
        double t0 = (low - origin) * inverseDirection;
        double t1 = (high - origin) * inverseDirection;
        if (inverseDirection < 0.0) {
            std::swap(t0, t1);
        }

        rayT.min = std::max(rayT.min, t0);
        rayT.max = std::min(rayT.max, t1);
        if (rayT.max <= rayT.min) {
            return false;
        }
    }
    return true;
}

}  // namespace r3d
```

Les tests couvrent chaque cas du slab test : traversée, rayon à côté, boîte derrière, boîte au-delà de $t_{\max}$, direction avec une composante nulle, boîte plate, et l'axe le plus long. Fichier `tests/aabb_test.cc` :

```cpp [tests/aabb_test.cc] id=s06-aabb-test
#include <catch2/catch_test_macros.hpp>

#include <limits>

#include "math/aabb.h"

using r3d::Point3;
using r3d::Ray;
using r3d::Vec3;

namespace {

const double INFINITE_DISTANCE =
    std::numeric_limits<double>::infinity();
const r3d::Interval ANY_FORWARD{0.001, INFINITE_DISTANCE};
const r3d::Aabb UNIT_BOX(Point3{-1, -1, -1}, Point3{1, 1, 1});
const Vec3 DOWN_Z{0, 0, -1};

}  // namespace

TEST_CASE("a ray through the box hits it", "[aabb]") {
    const Ray ray{Point3{0, 0, 5}, DOWN_Z};
    REQUIRE(UNIT_BOX.hit(ray, ANY_FORWARD));
}

TEST_CASE("a ray beside the box misses it", "[aabb]") {
    const Ray ray{Point3{3, 0, 5}, DOWN_Z};
    REQUIRE_FALSE(UNIT_BOX.hit(ray, ANY_FORWARD));
}

TEST_CASE("a box behind the ray is rejected", "[aabb]") {
    const Ray ray{Point3{0, 0, 5}, Vec3{0, 0, 1}};
    REQUIRE_FALSE(UNIT_BOX.hit(ray, ANY_FORWARD));
}

TEST_CASE("a box beyond tMax is rejected", "[aabb]") {
    const Ray ray{Point3{0, 0, 5}, DOWN_Z};
    const r3d::Interval tooShort{0.001, 3.0};
    REQUIRE_FALSE(UNIT_BOX.hit(ray, tooShort));
}

TEST_CASE("a zero direction component works", "[aabb]") {
    const Ray inside{Point3{0.5, 0.5, 5}, DOWN_Z};
    const Ray outside{Point3{1.5, 0.5, 5}, DOWN_Z};
    REQUIRE(UNIT_BOX.hit(inside, ANY_FORWARD));
    REQUIRE_FALSE(UNIT_BOX.hit(outside, ANY_FORWARD));
}

TEST_CASE("a flat box is padded and can be hit", "[aabb]") {
    const r3d::Aabb floor(Point3{-1, 0, -1}, Point3{1, 0, 1});
    const Ray ray{Point3{0, 1, 0}, Vec3{0, -1, 0}};
    REQUIRE(floor.max().y > floor.min().y);
    REQUIRE(floor.hit(ray, ANY_FORWARD));
}

TEST_CASE("longestAxis picks the widest extent", "[aabb]") {
    const r3d::Aabb tall(Point3{0, 0, 0}, Point3{1, 5, 2});
    const r3d::Aabb deep(Point3{0, 0, 0}, Point3{0, 0, 9});
    const r3d::Aabb both =
        r3d::Aabb::surrounding(UNIT_BOX, deep);
    REQUIRE(tall.longestAxis() == 1);
    REQUIRE(both.longestAxis() == 2);
}
```

### Chaque objet connaît sa boîte, à deux étages

Pour ranger des objets dans des boîtes, chacun doit savoir dire quelle boîte l'englobe. Mais « objet », ici, veut dire deux choses, et c'est là que l'architecture du jour 2 se voit.

La BVH ne range pas des sphères ni des triangles. Elle range ce que la scène contient : des `Hittable`. Une `Primitive` (une forme et son matériau), une liste, et bientôt un nœud de l'arbre. C'est donc `Hittable` qui doit répondre à la question.

Sauf qu'une `Primitive` ne sait rien de la géométrie : elle tient une forme et un matériau, et délègue. Sa boîte, c'est celle de sa forme. Le matériau n'y change rien : du verre ou du métal occupent exactement la même place. Donc `Shape` doit répondre aussi.

La question monte d'un étage à l'autre comme `intersect` monte en `hit` : la forme calcule, la primitive transmet. Exactement comme dans Three.js, où c'est la `BufferGeometry` qui porte `boundingBox`, pas le `Material` : un `Mesh` la lit sur sa géométrie.

**L'étage géométrie.** Dans `src/geometry/shape.h`, l'interface gagne une méthode pure, et le fichier inclut `math/aabb.h` :

```cpp [src/geometry/shape.h] id=s06-shape-h
#include "math/aabb.h"

// ... SurfaceHit, inchangé

class Shape {
public:
    virtual ~Shape() = default;
    virtual std::optional<SurfaceHit> intersect(
            const Ray& ray,
            Interval rayT) const = 0;
    virtual Aabb boundingBox() const = 0;
};
```

Tant qu'une forme ne répond pas à cette question, elle ne compile plus. C'est le compilateur qui donne la liste des endroits à modifier. Chaque forme calcule sa boîte **une fois**, à la construction, et la renvoie par copie : 48 octets, six nombres.

**La sphère.** Sa boîte est un cube centré sur elle, de côté deux fois le rayon. Dans `src/geometry/sphere.h`, la méthode et le membre qui la stocke :

```cpp [src/geometry/sphere.h] id=s06-sphere-h
    Aabb boundingBox() const override { return box_; }

private:
    Point3 center_;
    double radius_;
    Aabb box_;
```

Le constructeur de `src/geometry/sphere.cc` la calcule. C'est ici que le rayon ramené à zéro du jour 2 prend tout son sens : avec un rayon négatif, la boîte serait retournée.

```cpp [src/geometry/sphere.cc] id=s06-sphere-cc
Sphere::Sphere(const Point3& center, double radius)
    : center_(center), radius_(radius) {
    if (radius_ < 0.0) {
        radius_ = 0.0;
    }
    const Vec3 extent{radius_, radius_, radius_};
    box_ = Aabb(center_ - extent, center_ + extent);
}
```

**Le triangle.** Sa boîte est la plus petite qui contient ses trois sommets. Même ajout dans `src/geometry/triangle.h` :

```cpp [src/geometry/triangle.h] id=s06-triangle-h
    Aabb boundingBox() const override { return box_; }

private:
    Point3 a_;
    Point3 b_;
    Point3 c_;
    Vec3 normalA_;
    Vec3 normalB_;
    Vec3 normalC_;
    Aabb box_;
```

Et une ligne à la fin des deux constructeurs de `src/geometry/triangle.cc`. Ci-dessous, la fin du premier, puis le second en entier : son corps, vide jusqu'ici, reçoit la même ligne.

```cpp [src/geometry/triangle.cc] id=s06-triangle-cc
    box_ = Aabb::surrounding(Aabb(a, b), Aabb(c, c));
}

Triangle::Triangle(const Point3& a,
                   const Point3& b,
                   const Point3& c,
                   const Vec3& normalA,
                   const Vec3& normalB,
                   const Vec3& normalC)
    : a_(a), b_(b), c_(c),
      normalA_(normalA), normalB_(normalB), normalC_(normalC) {
    box_ = Aabb::surrounding(Aabb(a, b), Aabb(c, c));
}
```

**L'étage scène.** Dans `src/scene/hittable.h`, la même question rejoint l'interface `Hittable`. Pas d'include à ajouter : `Aabb` arrive déjà par `geometry/shape.h`.

```cpp [src/scene/hittable.h] id=s06-hittable-h
class Hittable {
public:
    virtual ~Hittable() = default;
    virtual std::optional<HitRecord> hit(
            const Ray& ray,
            Interval rayT) const = 0;
    virtual Aabb boundingBox() const = 0;
};

using HittablePtr = std::shared_ptr<const Hittable>;
```

**La primitive** ne calcule rien, elle demande à sa forme. Dans `src/scene/primitive.h` :

```cpp [src/scene/primitive.h] id=s06-primitive-h
    std::optional<HitRecord> hit(
            const Ray& ray,
            Interval rayT) const override;
    Aabb boundingBox() const override {
        return shape_->boundingBox();
    }
```

Voilà pourquoi la boîte n'est pas stockée dans la primitive : la forme l'a déjà, la copier serait garder deux fois la même information.

**La liste.** Sa boîte englobe tout ce qu'elle contient, et grossit à chaque ajout. Dans `src/scene/hittable_list.h`, la méthode et le membre :

```cpp [src/scene/hittable_list.h] id=s06-hittable-list-h
    Aabb boundingBox() const override { return box_; }

private:
    std::vector<HittablePtr> objects_;
    Aabb box_;
```

Et dans `src/scene/hittable_list.cc`, `add` agrandit la boîte avant de ranger l'objet :

```cpp [src/scene/hittable_list.cc] id=s06-hittable-list-cc
void HittableList::add(HittablePtr object) {
    box_ = Aabb::surrounding(box_, object->boundingBox());
    objects_.push_back(std::move(object));
}
```

Le matériau, l'intégrateur et le renderer n'ont pas bougé. La boîte est une question de place, et seuls ceux qui occupent de la place ont dû répondre.

### Des boîtes dans des boîtes

Un carton autour de Suzanne, c'est bien quand le rayon la rate. Quand il la touche, on retombe sur 15 744 tests.

Alors on recommence à l'intérieur. On coupe le carton en deux : deux cartons plus petits, chacun avec la moitié des triangles. Puis chaque moitié en deux, et ainsi de suite, jusqu'à des cartons qui ne contiennent plus qu'un ou deux triangles. On obtient un arbre : la grande boîte à la racine, les triangles aux feuilles. C'est une *Bounding Volume Hierarchy*, une BVH.

Un rayon descend cet arbre. À chaque boîte, une question : est-ce que je la traverse ? Non : toute la branche disparaît, avec tous ses triangles. Oui : on descend voir ses deux enfants.

### Pourquoi on passe de N à log N

C'est le principe du dictionnaire. Pour trouver un mot, personne ne lit toutes les pages : on ouvre au milieu, on regarde si le mot est avant ou après, et on recommence dans la bonne moitié. Chaque coup de pouce divise le travail restant par deux.

Pour un rayon qui touche un seul triangle, chaque niveau de l'arbre élimine la moitié des triangles restants. 15 744, puis 7 872, puis 3 936… En 14 étapes, on arrive à un seul. Le nombre de niveaux, c'est le nombre de fois qu'on peut diviser $n$ par deux, $\log_2 n$. Le coût par rayon passe de $O(n)$ à environ $O(\log n)$.

« Environ », parce qu'un rayon traverse souvent plusieurs boîtes au même niveau, et les boîtes de deux frères peuvent se chevaucher. Mais doubler le nombre de triangles n'ajoute qu'un niveau à l'arbre, là où la liste doublait le travail.

### Construire l'arbre

La construction la plus simple, celle de [Ray Tracing: The Next Week](https://raytracing.github.io/books/RayTracingTheNextWeek.html), est récursive :

1. Calculer la boîte qui englobe tous les objets du nœud.
2. S'il reste un ou deux objets : c'est une feuille, on s'arrête.
3. Sinon, choisir l'**axe le plus long** de la boîte (là où les objets sont le plus étalés).
4. Trier les objets selon le centre de leur boîte sur cet axe, couper à la **médiane**.
5. Recommencer sur chaque moitié.

Pourquoi l'axe le plus long ? Imagine une rangée de livres sur une étagère. Pour la couper en deux tas qui se gênent le moins possible, on coupe dans le sens de la longueur, pas dans l'épaisseur. Couper le long de l'axe où les objets sont le plus étalés donne deux boîtes enfants qui se recouvrent peu. Et moins elles se recouvrent, plus un rayon a de chances de n'en traverser qu'une.

Coupe à la médiane : les deux enfants ont le même nombre d'objets, donc l'arbre est équilibré et sa profondeur vaut $\log_2 n$. 15 744 triangles, 14 niveaux.

::devlog-figure{n="05" caption="Monte la profondeur : chaque niveau coupe les boîtes en deux selon leur axe le plus long. Déplace le rayon et compare les segments testés avec et sans BVH."}
  :::demo-bvh
  :::
::

### Parcourir l'arbre

À l'intersection, on part de la racine :

- le rayon rate la boîte du nœud : on saute tout le sous-arbre ;
- sinon : on interroge les deux enfants (qui sont soit des nœuds, soit directement des primitives).

Le gain supplémentaire vient de l'**ordre**. Si le premier enfant contient un impact à $t = 4$, on interroge le second avec $t_{\max} = 4$. Sa boîte commence peut-être à $t = 6$ : rejetée sans regarder dedans. C'est l'intervalle qui rétrécit du jour 2, appliqué à des boîtes. La démo va plus loin en visitant d'abord l'enfant le plus proche selon le signe de la direction sur l'axe de coupe ; la version ci-dessous garde l'ordre gauche puis droite, plus simple, et déjà très efficace.

### Un nouveau dossier : accel/

Où ranger ce nœud ? Pas dans `geometry/`. Une BVH n'est pas une forme : elle n'a pas de surface, pas de normale, elle ne renvoie jamais un `SurfaceHit` à elle. C'est une **façon de ranger** des objets de la scène, pour les interroger plus vite. Elle ne contient pas des formes nues, mais des `Hittable`, avec leur matériau : elle a donc besoin de `scene/`.

D'où un dossier à part, `accel/` (pour *acceleration structure*), au-dessus de `scene/` dans le graphe : `accel → scene`, et jamais l'inverse. `scene/` ne sait pas qu'une BVH existe. La liste reste une liste, et c'est `main` qui choisit lequel des deux il donne au renderer. Le jour où une grille uniforme ou une BVH aplatie arrivera, elle ira dans `accel/` à côté, sans que `scene/` le remarque.

Un nœud de l'arbre est un objet de la scène comme un autre : il a une boîte, il répond à un rayon. Il garde deux enfants, et c'est tout. Fichier `src/accel/bvh.h` :

```cpp [src/accel/bvh.h] id=s06-bvh-h
#pragma once

#include <memory>
#include <vector>

#include "scene/hittable.h"

namespace r3d {

class BvhNode final : public Hittable {
public:
    explicit BvhNode(
        std::vector<HittablePtr> objects);

    std::optional<HitRecord> hit(
            const Ray& ray,
            Interval rayT) const override;
    Aabb boundingBox() const override { return box_; }

private:
    HittablePtr left_;
    HittablePtr right_;
    Aabb box_;
};

}  // namespace r3d
```

Le fichier `src/accel/bvh.cc` contient les deux moitiés de l'algorithme : le constructeur qui trie et coupe, et `hit` qui descend l'arbre.

```cpp [src/accel/bvh.cc] id=s06-bvh-cc
#include "accel/bvh.h"

#include <algorithm>
#include <cstddef>
#include <stdexcept>

namespace r3d {

namespace {

double centroidOnAxis(const HittablePtr& object,
                      int axis) {
    return axisValue(object->boundingBox().centroid(), axis);
}

bool comesFirstOnX(const HittablePtr& a,
                   const HittablePtr& b) {
    return centroidOnAxis(a, 0) < centroidOnAxis(b, 0);
}

bool comesFirstOnY(const HittablePtr& a,
                   const HittablePtr& b) {
    return centroidOnAxis(a, 1) < centroidOnAxis(b, 1);
}

bool comesFirstOnZ(const HittablePtr& a,
                   const HittablePtr& b) {
    return centroidOnAxis(a, 2) < centroidOnAxis(b, 2);
}

void sortAlongAxis(
        std::vector<HittablePtr>& objects,
        int axis) {
    if (axis == 0) {
        std::sort(
            objects.begin(), objects.end(), comesFirstOnX);
    } else if (axis == 1) {
        std::sort(
            objects.begin(), objects.end(), comesFirstOnY);
    } else {
        std::sort(
            objects.begin(), objects.end(), comesFirstOnZ);
    }
}

}  // namespace

BvhNode::BvhNode(
        std::vector<HittablePtr> objects) {
    if (objects.empty()) {
        throw std::invalid_argument(
            "BvhNode: no object to store");
    }

    for (const HittablePtr& object : objects) {
        box_ = Aabb::surrounding(box_, object->boundingBox());
    }

    if (objects.size() == 1) {
        left_ = objects[0];
        right_ = objects[0];
        return;
    }
    if (objects.size() == 2) {
        left_ = objects[0];
        right_ = objects[1];
        return;
    }

    sortAlongAxis(objects, box_.longestAxis());

    // Splitting by count, not by position, always shrinks
    // both halves: no infinite recursion.
    const std::size_t middle = objects.size() / 2;
    std::vector<HittablePtr> leftHalf;
    std::vector<HittablePtr> rightHalf;
    for (std::size_t i = 0; i < objects.size(); ++i) {
        if (i < middle) {
            leftHalf.push_back(objects[i]);
        } else {
            rightHalf.push_back(objects[i]);
        }
    }

    left_ = std::make_shared<BvhNode>(leftHalf);
    right_ = std::make_shared<BvhNode>(rightHalf);
}

std::optional<HitRecord> BvhNode::hit(const Ray& ray,
                                      Interval rayT) const {
    if (!box_.hit(ray, rayT)) {
        return std::nullopt;
    }

    const std::optional<HitRecord> leftHit =
        left_->hit(ray, rayT);

    double rightLimit = rayT.max;
    if (leftHit.has_value()) {
        rightLimit = leftHit->surface.t;
    }
    const std::optional<HitRecord> rightHit =
        right_->hit(ray, Interval{rayT.min, rightLimit});

    if (rightHit.has_value()) {
        return rightHit;
    }
    return leftHit;
}

}  // namespace r3d
```

Les choix de cette implémentation :

- **Une fonction de comparaison par axe.** Trois fonctions nommées, une par axe, et une quatrième qui choisit la bonne. On pourrait écrire une seule lambda qui capture l'axe, mais trois fonctions de deux lignes se lisent sans rien savoir des lambdas.
- **Chaque nœud reçoit sa propre copie de la liste**, qu'il peut trier sans toucher à celle de l'appelant. Chaque moitié est recopiée, puis passée à un nouveau nœud. Ce sont des copies de pointeurs, pas des objets : quelques mégaoctets au total pour Suzanne, et la construction prend quelques millisecondes.
- **Une feuille à un objet** pointe deux fois vers lui, à gauche et à droite. L'objet est testé deux fois, mais `hit` n'a aucun cas particulier.
- **Des `HittablePtr` partout.** Le même alias que la liste, un pointeur partagé vers un `Hittable` constant. Un nœud de BVH est un `Hittable` comme un autre : on peut emboîter des arbres, ou mettre un arbre dans une liste. C'est ce que permettait l'interface `Hittable` du jour 2.
- **Le nœud lit `leftHit->surface.t`.** L'impact remonte tel quel, `HitRecord` complet avec son matériau : la BVH ne touche ni à la surface ni au matériau, elle choisit seulement le plus proche.

Le tri complet est en $O(n \log n)$ à chaque niveau. On pourrait faire mieux : `std::nth_element` place la médiane à sa place et partitionne autour en $O(n)$, sans trier le reste, et on éviterait les copies en travaillant sur des plages d'un seul vecteur. Le rendu sortirait identique. Ce serait une optimisation de la **construction**, qui ne pèse ici presque rien face au rendu : on ne la fait pas.

### Les pièges

- **La boîte doit contenir l'objet entier.** On coupe selon les **centres**, mais la boîte d'un nœud englobe les **boîtes**. Les boîtes des deux enfants se chevauchent souvent, c'est normal : une BVH partitionne les objets, pas l'espace.
- **Les centres identiques.** Une construction qui coupe au **milieu géométrique** de la boîte peut partir en récursion infinie si tous les objets ont le même centre : aucun ne passe de l'autre côté. Couper par **nombre** (la médiane) garantit que chaque moitié rétrécit, quelles que soient les positions. Le second test ci-dessous le vérifie.
- **La boîte plate**, déjà réglée par l'épaisseur minimale.

Le test principal compare la BVH à la liste sur 2 000 rayons aléatoires, au milieu de 200 sphères aléatoires : mêmes impacts, mêmes $t$. C'est le test qui donne le droit d'optimiser : tant qu'il passe, la BVH ne change pas l'image.

Les deux structures rangent des `Hittable`, donc chaque sphère est enveloppée dans une `Primitive`, avec un matériau gris partagé. Le test ne regarde pas ce matériau, mais une primitive en exige un : c'est la règle posée au jour 2, et le test la respecte plutôt que de la contourner avec `nullptr`. Fichier `tests/bvh_test.cc` :

```cpp [tests/bvh_test.cc] id=s06-bvh-test
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>

#include <limits>
#include <memory>
#include <optional>
#include <vector>

#include "accel/bvh.h"
#include "geometry/sphere.h"
#include "material/material.h"
#include "math/rng.h"
#include "scene/hittable_list.h"
#include "scene/primitive.h"

using Catch::Matchers::WithinAbs;

namespace {

const auto GREY = std::make_shared<r3d::Lambertian>(
    r3d::Color{0.5, 0.5, 0.5});

std::shared_ptr<r3d::Primitive> ball(const r3d::Point3& center,
                                     double radius) {
    const auto sphere =
        std::make_shared<r3d::Sphere>(center, radius);
    return std::make_shared<r3d::Primitive>(sphere, GREY);
}

}  // namespace

TEST_CASE(
    "the BVH finds the same closest "
    "hit as the list", "[bvh]") {
    r3d::Rng rng(11);
    std::vector<std::shared_ptr<const r3d::Hittable>> objects;
    r3d::HittableList list;
    for (int i = 0; i < 200; ++i) {
        const double x = rng.uniformBetween(-10, 10);
        const double y = rng.uniformBetween(-10, 10);
        const double z = rng.uniformBetween(-10, 10);
        const double radius = rng.uniformBetween(0.1, 1.0);
        const r3d::Point3 center{x, y, z};
        const auto primitive = ball(center, radius);
        objects.push_back(primitive);
        list.add(primitive);
    }
    const r3d::BvhNode bvh(objects);
    const r3d::Interval anyForward{
        0.001, std::numeric_limits<double>::infinity()};

    for (int i = 0; i < 2000; ++i) {
        const r3d::Ray ray{
            r3d::Point3{0, 0, 0}, r3d::randomUnitVector(rng)};
        const std::optional<r3d::HitRecord> expected =
            list.hit(ray, anyForward);
        const std::optional<r3d::HitRecord> actual =
            bvh.hit(ray, anyForward);

        REQUIRE(expected.has_value() == actual.has_value());
        if (expected.has_value()) {
            REQUIRE_THAT(
                actual->surface.t,
                WithinAbs(expected->surface.t, 1e-12));
        }
    }
}

TEST_CASE(
    "objects sharing the same centre do not break the build",
    "[bvh]") {
    std::vector<std::shared_ptr<const r3d::Hittable>> objects;
    for (int i = 0; i < 9; ++i) {
        objects.push_back(ball(r3d::Point3{0, 0, -5}, 1.0 + i));
    }
    const r3d::BvhNode bvh(objects);
    const r3d::Ray ray{
        r3d::Point3{0, 0, 0}, r3d::Vec3{0, 0, -1}};
    const r3d::Interval anyForward{
        0.001, std::numeric_limits<double>::infinity()};
    const std::optional<r3d::HitRecord> hit =
        bvh.hit(ray, anyForward);
    REQUIRE(hit.has_value());
}
```

### Brancher la BVH

Dans `main.cc`, on garde la liste derrière une option `--no-bvh`, pour pouvoir mesurer l'écart. Trois ajouts dans `src/main.cc` : l'include, le champ d'option, et la fin de la construction de la scène.

```cpp [src/main.cc] id=s06-main-cc
#include "accel/bvh.h"

struct Options {
    // ... champs existants
    bool useBvh = true;
};

// dans parseOptions, en tête de la chaîne de if :
        if (arg == "--no-bvh") {
            options.useBvh = false;
        } else if (arg == "--threads" && hasValue) {

// à la fin de buildScene, avant la liste :
    if (options.useBvh) {
        const auto bvh =
            std::make_shared<r3d::BvhNode>(objects);
        return LoadedScene{bvh, triangleCount};
    }
```

`objects` est le vecteur de `HittablePtr` déjà rempli par `buildScene` : chaque triangle et chaque sphère, enveloppés par `place` dans une `Primitive` avec leur matériau. On le donne tel quel à l'arbre. Le renderer et l'intégrateur reçoivent un `const Hittable&` : qu'il y ait derrière une liste ou un arbre, ils ne le savent pas, et ils n'ont pas changé d'une ligne.

Et la ligne de statistiques dit dans quel mode on est :

```cpp [src/main.cc] id=s06-main-stats
        std::clog << scene.triangleCount
            << " triangles, BVH ";
        if (options.useBvh) {
            std::clog << "oui\n";
        } else {
            std::clog << "non\n";
        }
        std::clog << seconds << " s, " << megaRaysPerSecond
            << " Mrays/s\n";
```

Le sol et les deux sphères entrent dans l'arbre avec les triangles. La sphère du sol a une boîte énorme, 2 000 unités de côté : elle se retrouve seule dans sa branche dès le premier niveau, et ne gêne pas le reste.

Recompiler, vérifier que les tests passent, puis mesurer avec et sans BVH, et rendre l'image finale :

```bash id=s06-run
cmake --build build-release
ctest --test-dir build --output-on-failure
./build-release/r3d --width 200 --spp 4 --threads 1 > /dev/null
./build-release/r3d --width 200 --spp 4 --threads 1 --no-bvh > /dev/null
./build-release/r3d > suzanne.ppm
```

**Avant / après.** Sur le banc d'essai (200 × 112, 4 échantillons, un thread, Release, médiane de trois) : **9,37 s** sans BVH, **0,081 s** avec. ×116, et l'image est identique au bit près : le test le garantit, la comparaison des fichiers le confirme. Aucune des optimisations précédentes n'approchait cet ordre de grandeur, parce qu'aucune ne changeait le nombre de tests par rayon.

### Pour aller plus loin

La coupe à la médiane est simple, mais pas optimale : elle ignore la taille des boîtes produites. La référence, c'est la *Surface Area Heuristic* (SAH) : on choisit la coupe qui minimise le coût attendu, proportionnel à la surface des boîtes enfants fois le nombre d'objets dedans. L'idée : une grande boîte a plus de chances d'être traversée qu'une petite. Le [chapitre BVH de Physically Based Rendering](https://pbr-book.org/4ed/Primitives_and_Intersection_Acceleration/Bounding_Volume_Hierarchies) la détaille, ainsi que l'aplatissement de l'arbre en tableau contigu pour être gentil avec le cache.

Pointeurs partagés ou tableau plat ? Les `shared_ptr` sont simples et suffisent pour démarrer. Un tableau de nœuds contigus avec des index est plus rapide (moins de sauts en mémoire, pas d'appel virtuel par nœud), mais plus dur à déboguer. Commence simple, mesure, et décide avec un chiffre. Et si ce jour vient, la BVH plate ira dans `accel/`, à côté de celle-ci : ni la scène ni l'intégrateur n'auront à le savoir.

::devlog-section{num="07" kicker="RÉCAP" title="Ce qu'on a construit, et en combien de temps."}
::

### Les chiffres

Même scène, même résolution, même nombre d'échantillons, médiane de trois mesures. Suzanne subdivisée, 15 744 triangles, 200 × 112, 4 échantillons, profondeur 10, environ 188 000 rayons. Apple M1 Max.

| Build | Threads | BVH | Temps | Mrays/s | Gain cumulé |
|---|---|---|---|---|---|
| Debug | 1 | non | 126,9 s | 0,0015 | ×1 |
| Release | 1 | non | 9,37 s | 0,020 | ×13,5 |
| Release | 10 | non | 1,47 s | 0,128 | ×86 |
| Release | 1 | oui | 0,081 s | 2,33 | ×1 570 |
| Release | 10 | oui | 0,015 s | 12,5 | ×8 400 |
| Debug | 10 | oui | 0,12 s | 1,56 | ×1 060 |

Ce tableau raconte la journée dans l'ordre où je l'ai vécue.

J'ai commencé par le gain gratuit : passer en Release, ×13,5 sans toucher une ligne. Puis les threads, qui multiplient encore par six. À ce stade, j'avais l'impression d'avoir bien travaillé. Le rendu restait pourtant inutilisable sur une vraie image.

Puis la BVH : ×116 à un thread, à elle seule. C'est la différence entre deux familles d'optimisations. Le Release et les threads sont des multiplicateurs constants : ils font le même travail plus vite. La BVH change la **complexité** : elle fait moins de travail.

Les gains se multiplient. Release, threads et BVH ensemble : plus de huit mille fois plus rapide que la première version, sans changer un pixel. Les tests du renderer et de la BVH le garantissent.

La dernière ligne est celle que je retiens. **Avec BVH, même le Debug multithread bat le Release monothread sans BVH**, d'un facteur 80. Un bon algorithme dans un build lent bat un mauvais algorithme dans un build rapide.

Un détail, enfin : à 10 threads avec BVH, le gain des threads n'est plus que ×5,4. L'image est si petite (28 tuiles) que la fin du rendu laisse des cœurs sans travail. Sur une vraie image, ça remonte.

Le rendu final, 600 × 337, 64 échantillons, environ 27 millions de rayons : **1,3 seconde**, à 20 Mrays/s. Sans BVH ni threads, en Debug, la même image aurait pris environ cinq heures.

::devlog-your-render{src="/renders/r3d/jour-3.png" alt="Suzanne subdivisée en terre cuite, entre une sphère de verre et une sphère de métal, sur un sol gris" caption="Rendu de référence · 15 744 triangles · 600 × 337, 64 échantillons, profondeur 10 · BVH, 10 threads · 1,3 s"}
::

### Le dépôt

```
CMakeLists.txt               + Threads::Threads, aabb.cc, triangle.cc, obj.cc, bvh.cc
assets/suzanne.obj           exporté depuis Blender
src/
├── main.cc                  options, chrono, scène OBJ, BVH ou liste
├── math/
│   ├── vec3.h               + axisValue
│   ├── ray.h, interval.h, rng.h
│   └── aabb.h, aabb.cc      slab test, boîte vide neutre, padding
├── image/image.h, image.cc
├── io/
│   ├── ppm.h, ppm.cc
│   └── obj.h, obj.cc        parseObj (indices), makeTriangles → formes
├── geometry/
│   ├── shape.h              SurfaceHit, Shape + boundingBox()
│   ├── sphere.h, .cc
│   └── triangle.h, .cc      Möller–Trumbore, normales lissées
├── material/material.h, .cc
├── scene/
│   ├── hittable.h           HitRecord, Hittable + boundingBox()
│   ├── primitive.h, .cc     une forme + un matériau
│   └── hittable_list.h, .cc
├── accel/bvh.h, bvh.cc      médiane sur l'axe le plus long
├── integrator/
│   ├── integrator.h         Integrator, TraceStats
│   ├── sky.h
│   ├── normals.h, .cc
│   └── path.h, .cc
├── camera/camera.h, .cc
└── render/renderer.h, .cc   tuiles, compteur atomique, Rng par tuile
tests/                       47 tests, 11 fichiers
```

Et qui dépend de qui. Une flèche se lit « inclut » ; aucune ne remonte.

```
main → render → integrator → scene → material → geometry → math
main → accel → scene
main → io → image, geometry
render → camera, image
```

Trois dossiers sont arrivés aujourd'hui sans déranger les autres : le triangle s'est glissé dans `geometry/`, le parser dans `io/`, la BVH dans `accel/`. `accel/` est la seule branche neuve du graphe, et elle se branche par le haut : elle connaît `scene/`, personne en dessous ne la connaît.

### Ce que l'architecture a permis

Ce qui m'a frappé, c'est à quel point les décisions des jours précédents ont fait le travail à ma place.

Le `Rng` passé en paramètre au jour 2 a rendu le multithread trivial et l'image déterministe. Les méthodes `const` ont rendu le partage de la scène entre threads sûr, sans verrou. L'intervalle qui rétrécit a donné le parcours de la BVH gratuitement.

**Le triangle est arrivé sans toucher aux matériaux, à l'intégrateur ni au renderer.** C'est une `Shape` : il sait dire où un rayon le touche, et rien d'autre. Le matériau lui est attaché dans `main`, par une `Primitive`, exactement comme pour la sphère. Le parser ne connaît que les formes : `parseObj` se teste avec des chaînes de caractères, `makeTriangles` fait le pont vers `geometry/`, et `io/` n'a jamais entendu parler de terre cuite.

**La BVH s'est branchée sans toucher à l'intégrateur.** `PathIntegrator` reçoit un `const Hittable&` depuis le jour 2. Une liste, un arbre, un arbre d'arbres : il ne voit pas la différence. C'est le principe ouvert / fermé : on étend en ajoutant une implémentation, pas en modifiant celui qui s'en sert. Et parce que tous respectent le même contrat (Liskov), un nœud contient indifféremment des primitives, des listes ou d'autres nœuds.

Tout n'a pas été gratuit, et c'est honnête de le dire. Le compteur de rayons a ajouté un paramètre à `Integrator::radiance` : les deux intégrateurs ont dû suivre. `boundingBox()` a touché deux interfaces, donc chaque forme et chaque `Hittable`. Changer une interface coûte toutes ses implémentations ; le compilateur fait la liste, mais il faut la parcourir. C'est pour ça qu'une interface ne naît pas « au cas où ».

Et surtout, on a mesuré avant d'optimiser, et après. Chaque ligne du tableau correspond à une option de la ligne de commande : n'importe qui peut refaire la mesure.

### Ce qui reste prévu, et ce qui le déclenchera

Plusieurs pièces du moteur cible n'existent toujours pas. Ce n'est pas un oubli : aucune n'a encore son deuxième cas concret.

- **`Film`** : l'image est aujourd'hui un simple tableau de pixels que le renderer remplit. Un film qui accumule les échantillons naîtra avec le rendu progressif, ou avec une deuxième sortie que le PPM (EXR, aperçu en direct).
- **`Scene` et `Background`** : le monde est un `Hittable`, et le ciel une fonction de l'intégrateur. Une vraie `Scene` arrivera avec un deuxième fond (une image d'environnement) ou avec des lumières qu'il faut pouvoir lister.
- **Une interface `Camera`** : une seule caméra, la perspective. L'interface viendra avec la deuxième : orthographique, ou panoramique.
- **`app/`** : `main` lit les options, construit la scène et lance le rendu. Le jour où il y aura un fichier de scène à charger, ou un deuxième point d'entrée (une fenêtre interactive), ce travail quittera `main`.
- **Les textures** : une couleur qui varie sur la surface demande une interface `Texture`, et des coordonnées de surface dans `SurfaceHit`. Déclencheur : le premier damier, ou la première image plaquée sur Suzanne.
- **Les lumières** : pour l'instant, toute la lumière vient du ciel. Le premier objet qui émet de la lumière ajoutera un matériau émissif, puis l'échantillonnage direct des sources quand le bruit l'exigera.

Chacune a sa place réservée dans le graphe. Aucune ne demandera de défaire ce qui existe.
