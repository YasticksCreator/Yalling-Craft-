using System;

class Program
{
    static void Main()
    {
        Random random = new Random();

        string[] roasts =
        {
            "Ton cerveau est en mode économie d'énergie.",
            "Même Windows XP est plus intelligent que toi.",
            "Erreur 404 : intelligence introuvable.",
            "Ton PC réfléchit plus vite que toi.",
            "Google a abandonné les recherches sur toi."
        };

        Console.Write("Entre ton prénom : ");
        string prenom = Console.ReadLine();

        Console.WriteLine("\nAnalyse de " + prenom + " en cours...");

        System.Threading.Thread.Sleep(2000);

        Console.WriteLine("\nRésultat : " + roasts[random.Next(roasts.Length)]);
    }
}
