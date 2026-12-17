using System;
using System.IO;
using System.Security.Cryptography;
using System.Text.Json;
using System.Threading;

namespace Gra_RPG
{
    public static class ZapisGry
    {
        private static readonly string SciezkaPliku = "biblioteka.json";

        public static void Zapisz(bohater gracz)
        {
            var opcje = new JsonSerializerOptions { WriteIndented = true };
            string jsonString = JsonSerializer.Serialize(gracz, opcje);
            File.WriteAllText(SciezkaPliku, jsonString);
        }

        public static bohater Wczytaj()
        {
            if (!File.Exists(SciezkaPliku)) return null;

            string jsonString = File.ReadAllText(SciezkaPliku);

            if (string.IsNullOrWhiteSpace(jsonString)) return null;

            try
            {
                bohater gracz = JsonSerializer.Deserialize<bohater>(jsonString);

                if (gracz == null) return null;

                gracz.mikstury = gracz.mikstury ?? new Mikstury();
                gracz.ekwipunek = gracz.ekwipunek ?? new Ekwipunek();

                return gracz;
            }
            catch (JsonException ex)
            {
                throw new InvalidDataException("Plik zapisu gry jest uszkodzony.", ex);
            }
        }

        public static void UsunZapis()
        {
            if (File.Exists(SciezkaPliku))
            {
                File.Delete(SciezkaPliku);
            }
        }
    }

    public class Mikstury
    {
        public int Sila { get; set; } = 0;
        public int Szybkosc { get; set; } = 0;
        public int Defensywa { get; set; } = 0;
        public int Leczenie { get; set; } = 0;
    }

    public class Przedmiot
    {
        public string Slot { get; set; }
        public string Nazwa { get; set; }
        public int Cena { get; set; }
        public int Atk { get; set; }
        public int Def { get; set; }
        public int HP { get; set; }
        public int Mana { get; set; }
        public int Kryt { get; set; }
    }

    public class Ekwipunek
    {
        public int zloto { get; set; } = 0;
        public Przedmiot Helm { get; set; }
        public Przedmiot Klata { get; set; }
        public Przedmiot Spodnie { get; set; }
        public Przedmiot Buty { get; set; }
        public Przedmiot Bron { get; set; }
        public Przedmiot Artefakt { get; set; }
    }

    public class bohater
    {
        public string nick { get; set; }
        public string klasa { get; set; }
        public string wyspa { get; set; }
        public int mana { get; set; }
        public int level { get; set; }
        public int xp { get; set; }
        public int defensywa { get; set; }
        public int zloto { get; set; }
        public Mikstury mikstury { get; set; } = new Mikstury();
        public Ekwipunek ekwipunek { get; set; } = new Ekwipunek();
        public int BazoweMaxHP { get; set; }
        public int HP { get; set; }
        public int BazowyAtak { get; set; }
        public int CalkowityAtak { get; set; }
        public bool Samouczek { get; set; } = false;
        public int NumerZadania { get; set; } = 1;
        public int AktywnyQuestGrega { get; set; } = 0;
        public int AktywnyQuestWiedzmy { get; set; } = 0;
        public int AktywnyQuestDzordzo { get; set; } = 0;
        public bool ZakonczonyQuestlineGrega { get; set; } = false;
        public bool ZakonczonyQuestlineWiedzmy { get; set; } = false;
        public bool ZakonczonyQuestlineDzordzo { get; set; } = false;
        public int ZabiteSlabeGhoule { get; set; } = 0;
        public int ZabiteGhoule { get; set; } = 0;
        public int ZabiteSilneGhoule { get; set; } = 0;
        public int ZabiteDowolneGhoule { get; set; } = 0;
        public int ZabiciUpadliRycerze { get; set; } = 0;
        public int ZabiciRycerzePrzysiegi { get; set; } = 0;
        public int ZabiciPaladyni { get; set; } = 0;
        public int ZabiteDowolneRycerze { get; set; } = 0;
        public bool PokonanyDowodcaRycerzy { get; set; } = false;
        public int ZabiciRezonatorzy { get; set; } = 0;
        public int ZabiciZroslacy { get; set; } = 0;
        public int ZabiciSkoczcy { get; set; } = 0;

        public bool CzyZyje()
        {
            return HP > 0;
        }
    }

    public class Przeciwnik
    {
        public string Nazwa { get; set; }
        public int Level { get; set; }
        public int HP { get; set; }
        public int Atak { get; set; }
        public int NagrodaXP { get; set; }
        public int NagrodaZloto { get; set; }
        public string Kolor { get; set; } = "bialy";

        public bool CzyZyje()
        {
            return HP > 0;
        }
    }

    internal class Program
    {
        private static readonly Random losuj = new Random();

        // =====================================================================
        //                OBLICZANIE DEFENSYWY I KRYTYKÓW
        // =====================================================================
        static double PobierzRedukcjeObrony(int defensywaGracza)
        {
            double redukcja = defensywaGracza * 0.0003; // 100 Def = 3% redukcji, 2000 Def = 60% redukcji
            return Math.Min(0.80, redukcja); // Maksymalnie 80% redukcji
        }

        static int ObliczObrazenia(int atakPrzeciwnika, int defensywaGracza)
        {
            double redukcja = PobierzRedukcjeObrony(defensywaGracza);
            int otrzymaneObrazenia = (int)Math.Round(atakPrzeciwnika * (1.0 - redukcja));
            return Math.Max(1, otrzymaneObrazenia);
        }

        static int PobierzSzanseNaKryt(bohater gracz)
        {
            int szansa = 5; // Bazowe 5% szansy na krytyk
            if (gracz.ekwipunek.Bron != null) szansa += gracz.ekwipunek.Bron.Kryt;
            if (gracz.ekwipunek.Artefakt != null) szansa += gracz.ekwipunek.Artefakt.Kryt;
            return Math.Min(100, szansa);
        }

        static int ObliczAtakGracza(bohater gracz, out bool czyKrytyk)
        {
            int szansaNaKryt = PobierzSzanseNaKryt(gracz);
            if (losuj.Next(1, 101) <= szansaNaKryt)
            {
                czyKrytyk = true;
                return (int)Math.Round(gracz.CalkowityAtak * 1.5);
            }

            czyKrytyk = false;
            return gracz.CalkowityAtak;
        }

        static void SprawdzAwans(bohater gracz)
        {
            while (gracz.xp >= 100)
            {
                gracz.xp -= 100;
                gracz.level++;
                gracz.BazoweMaxHP += 15;
                gracz.HP = gracz.BazoweMaxHP;
                gracz.BazowyAtak += 3;
                gracz.CalkowityAtak += 3;
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine("\nAWANS!");
                Console.ResetColor();
                Console.WriteLine($"Osiągnąłeś {gracz.level} poziom! Twoje HP zostało odnowione.");
            }
        }

        static void PokazStatystyki(bohater gracz)
        {
            double redukcjaProcent = PobierzRedukcjeObrony(gracz.defensywa) * 100.0;
            Console.WriteLine("\n========================================");
            Console.WriteLine("           STATYSTYKI POSTACI           ");
            Console.WriteLine("========================================");
            Console.WriteLine($"Nick: {gracz.nick} ({gracz.klasa}) | Wyspa: {gracz.wyspa}");
            Console.WriteLine($"Poziom: {gracz.level} ({gracz.xp}/100 XP)");
            Console.WriteLine($"HP: {gracz.HP}/{gracz.BazoweMaxHP} | Mana: {gracz.mana}");
            Console.WriteLine($"Atak: {gracz.CalkowityAtak} (Kryt: {PobierzSzanseNaKryt(gracz)}%)");
            Console.WriteLine($"Defensywa: {gracz.defensywa} (Redukcja obrażeń: {redukcjaProcent:F1}%)");
            Console.WriteLine($"Złoto: {gracz.zloto}");
            Console.WriteLine("----------------------------------------");
            Console.WriteLine("ZAŁOŻONY EKWIPUNEK:");
            Console.WriteLine($"  Hełm:     {gracz.ekwipunek.Helm?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Klata:    {gracz.ekwipunek.Klata?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Spodnie:  {gracz.ekwipunek.Spodnie?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Buty:     {gracz.ekwipunek.Buty?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Broń:     {gracz.ekwipunek.Bron?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Artefakt: {gracz.ekwipunek.Artefakt?.Nazwa ?? "Brak"}");
            Console.WriteLine("----------------------------------------");
            Console.WriteLine($"MIKSTURY: Leczenie: {gracz.mikstury.Leczenie} | Siła: {gracz.mikstury.Sila} | Szybkość: {gracz.mikstury.Szybkosc} | Defensywa: {gracz.mikstury.Defensywa}");
            Console.WriteLine("========================================");
        }

        // =====================================================================
        //                              KOWAL
        // =====================================================================
        static Przedmiot PobierzZalozony(bohater gracz, string slot)
        {
            switch (slot)
            {
                case "Helm": return gracz.ekwipunek.Helm;
                case "Klata": return gracz.ekwipunek.Klata;
                case "Spodnie": return gracz.ekwipunek.Spodnie;
                case "Buty": return gracz.ekwipunek.Buty;
                case "Bron": return gracz.ekwipunek.Bron;
                default: return gracz.ekwipunek.Artefakt;
            }
        }

        static void UstawZalozony(bohater gracz, Przedmiot p)
        {
            switch (p.Slot)
            {
                case "Helm": gracz.ekwipunek.Helm = p; break;
                case "Klata": gracz.ekwipunek.Klata = p; break;
                case "Spodnie": gracz.ekwipunek.Spodnie = p; break;
                case "Buty": gracz.ekwipunek.Buty = p; break;
                case "Bron": gracz.ekwipunek.Bron = p; break;
                default: gracz.ekwipunek.Artefakt = p; break;
            }
        }

        static void Kup(bohater gracz, string slot, string nazwa, int cena, int atk, int def, int hp, int mana, int kryt)
        {
            Przedmiot obecny = PobierzZalozony(gracz, slot);

            if (obecny != null && obecny.Nazwa == nazwa)
            {
                Console.WriteLine("Już masz ten przedmiot założony.");
                return;
            }

            if (gracz.zloto < cena)
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"Nie masz wystarczająco złota! Brakuje Ci {cena - gracz.zloto} złota.");
                Console.ResetColor();
                return;
            }

            gracz.zloto -= cena;

            if (obecny != null)
            {
                gracz.BazowyAtak -= obecny.Atk;
                gracz.CalkowityAtak -= obecny.Atk;
                gracz.defensywa -= obecny.Def;
                gracz.BazoweMaxHP -= obecny.HP;
                gracz.mana = Math.Max(0, gracz.mana - obecny.Mana);

                if (gracz.HP > gracz.BazoweMaxHP)
                    gracz.HP = gracz.BazoweMaxHP;
            }

            Przedmiot nowy = new Przedmiot
            {
                Slot = slot,
                Nazwa = nazwa,
                Cena = cena,
                Atk = atk,
                Def = def,
                HP = hp,
                Mana = mana,
                Kryt = kryt
            };

            UstawZalozony(gracz, nowy);

            gracz.BazowyAtak += atk;
            gracz.CalkowityAtak += atk;
            gracz.defensywa += def;
            gracz.BazoweMaxHP += hp;
            gracz.HP = Math.Min(gracz.HP + hp, gracz.BazoweMaxHP);
            gracz.mana += mana;

            ZapisGry.Zapisz(gracz);

            Console.WriteLine($"Kupiono '{nazwa}'. Przedmiot został założony.");
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"Po kupnie zostało ci {gracz.zloto} złota.");
            Console.ResetColor();
        }

        static void PokazZloto(bohater gracz)
        {
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"Posiadasz {gracz.zloto} złota\n");
            Console.ResetColor();
        }

        static void KategoriaHelmy(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- HEŁMY ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Hełm garnczkowy (Def:30 HP:35 Mana:10) - 50g");
                Console.WriteLine("2. Przyłbica (Def:40 HP:60 Mana:20) - 75g");
                Console.WriteLine("3. Czapka Maga (Def:15 HP:40 Mana:100) - 60g");
                Console.WriteLine("4. Hełm wikinga (Def:60 HP:80 Mana:5) - 70g");
                Console.WriteLine("5. Hełm paladyna (Def:100 HP:100 Mana:50) - 150g");
                Console.WriteLine("6. Korona Króla Szczurów (Def:25 HP:50 Mana:150) - 110g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Helm", "Hełm garnczkowy", 50, 0, 30, 35, 10, 0); break;
                    case "2": Kup(gracz, "Helm", "Przyłbica", 75, 0, 40, 60, 20, 0); break;
                    case "3": Kup(gracz, "Helm", "Czapka Maga", 60, 0, 15, 40, 100, 0); break;
                    case "4": Kup(gracz, "Helm", "Hełm wikinga", 70, 0, 60, 80, 5, 0); break;
                    case "5": Kup(gracz, "Helm", "Hełm paladyna", 150, 0, 100, 100, 50, 0); break;
                    case "6": Kup(gracz, "Helm", "Korona Króla Szczurów", 110, 0, 25, 50, 150, 0); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaNapiersniki(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- NAPIERŚNIKI ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Kirys płytowy (Def:70 HP:100 Mana:25) - 70g");
                Console.WriteLine("2. Napierśnik z łusek smoka (Def:250 HP:150 Mana:100) - 250g");
                Console.WriteLine("3. Skórzana klata (Def:30 HP:35 Mana:10) - 50g");
                Console.WriteLine("4. Kirys z mythrilu (Def:120 HP:100 Mana:75) - 130g");
                Console.WriteLine("5. Kamizelka rybaka (Def:50 HP:35 Mana:80) - 75g");
                Console.WriteLine("6. Szata Arcymaga z Biedronki (Def:40 HP:60 Mana:220) - 160g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Klata", "Kirys płytowy", 70, 0, 70, 100, 25, 0); break;
                    case "2": Kup(gracz, "Klata", "Napierśnik z łusek smoka", 250, 0, 250, 150, 100, 0); break;
                    case "3": Kup(gracz, "Klata", "Skórzana klata", 50, 0, 30, 35, 10, 0); break;
                    case "4": Kup(gracz, "Klata", "Kirys z mythrilu", 130, 0, 120, 100, 75, 0); break;
                    case "5": Kup(gracz, "Klata", "Kamizelka rybaka", 75, 0, 50, 35, 80, 0); break;
                    case "6": Kup(gracz, "Klata", "Szata Arcymaga z Biedronki", 160, 0, 40, 60, 220, 0); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaSpodnie(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- SPODNIE ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Lniane gacie (Def:15 HP:25 Mana:15) - 30g");
                Console.WriteLine("2. Skórzane nogawice (Def:45 HP:55 Mana:10) - 65g");
                Console.WriteLine("3. Kolcze rajtuzy (Def:85 HP:90 Mana:20) - 110g");
                Console.WriteLine("4. Szaty zaklinacza (Def:30 HP:50 Mana:140) - 120g");
                Console.WriteLine("5. Nagolenniki paladyna (Def:130 HP:150 Mana:60) - 210g");
                Console.WriteLine("6. Spodnie ze skóry krowy (Def:200 HP:300 Mana:150) - 400g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Spodnie", "Lniane gacie", 30, 0, 15, 25, 15, 0); break;
                    case "2": Kup(gracz, "Spodnie", "Skórzane nogawice", 65, 0, 45, 55, 10, 0); break;
                    case "3": Kup(gracz, "Spodnie", "Kolcze rajtuzy", 110, 0, 85, 90, 20, 0); break;
                    case "4": Kup(gracz, "Spodnie", "Szaty zaklinacza", 120, 0, 30, 50, 140, 0); break;
                    case "5": Kup(gracz, "Spodnie", "Nagolenniki paladyna", 210, 0, 130, 150, 60, 0); break;
                    case "6": Kup(gracz, "Spodnie", "Spodnie ze skóry krowy", 400, 0, 200, 300, 150, 0); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaButy(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- BUTY ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Dziurawe sandały (Def:10 HP:15 Mana:5) - 20g");
                Console.WriteLine("2. Skórzane trzewiki (Def:25 HP:35 Mana:15) - 45g");
                Console.WriteLine("3. Gumowce wujka Staszka (Def:55 HP:80 Mana:30) - 85g");
                Console.WriteLine("4. Klapki Kubota (Def:20 HP:40 Mana:120) - 95g");
                Console.WriteLine("5. Pancerne sabatony (Def:90 HP:110 Mana:25) - 140g");
                Console.WriteLine("6. Buty siedmiomilowe (Def:160 HP:200 Mana:130) - 320g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Buty", "Dziurawe sandały", 20, 0, 10, 15, 5, 0); break;
                    case "2": Kup(gracz, "Buty", "Skórzane trzewiki", 45, 0, 25, 35, 15, 0); break;
                    case "3": Kup(gracz, "Buty", "Gumowce wujka Staszka", 85, 0, 55, 80, 30, 0); break;
                    case "4": Kup(gracz, "Buty", "Klapki Kubota", 95, 0, 20, 40, 120, 0); break;
                    case "5": Kup(gracz, "Buty", "Pancerne sabatony", 140, 0, 90, 110, 25, 0); break;
                    case "6": Kup(gracz, "Buty", "Buty siedmiomilowe", 320, 0, 160, 200, 130, 0); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaMiecze(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- MIECZE ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Zardzewiały scyzoryk (Atk:25 Kryt:5% Mana:0) - 40g");
                Console.WriteLine("2. Żelazny miecz (Atk:55 Kryt:10% Mana:10) - 80g");
                Console.WriteLine("3. Ostrze z mythrilu (Atk:110 Kryt:15% Mana:35) - 150g");
                Console.WriteLine("4. Katana z Podlasia (Atk:165 Kryt:30% Mana:20) - 240g");
                Console.WriteLine("5. Smoczy Pogromca (Atk:260 Kryt:20% Mana:80) - 400g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Bron", "Zardzewiały scyzoryk", 40, 25, 0, 0, 0, 5); break;
                    case "2": Kup(gracz, "Bron", "Żelazny miecz", 80, 55, 0, 0, 10, 10); break;
                    case "3": Kup(gracz, "Bron", "Ostrze z mythrilu", 150, 110, 0, 0, 35, 15); break;
                    case "4": Kup(gracz, "Bron", "Katana z Podlasia", 240, 165, 0, 0, 20, 30); break;
                    case "5": Kup(gracz, "Bron", "Smoczy Pogromca", 400, 260, 0, 0, 80, 20); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaWlocznie(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- WŁÓCZNIE ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Zaostrzony kij od szczotki (Atk:30 Kryt:10% Mana:5) - 45g");
                Console.WriteLine("2. Włócznia strażnika (Atk:65 Kryt:15% Mana:15) - 90g");
                Console.WriteLine("3. Halabarda bojowa (Atk:120 Kryt:12% Mana:25) - 160g");
                Console.WriteLine("4. Trójząb Posejdona z Bałtyku (Atk:175 Kryt:22% Mana:90) - 250g");
                Console.WriteLine("5. Smocza Pika (Atk:245 Kryt:25% Mana:60) - 360g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Bron", "Zaostrzony kij od szczotki", 45, 30, 0, 0, 5, 10); break;
                    case "2": Kup(gracz, "Bron", "Włócznia strażnika", 90, 65, 0, 0, 15, 15); break;
                    case "3": Kup(gracz, "Bron", "Halabarda bojowa", 160, 120, 0, 0, 25, 12); break;
                    case "4": Kup(gracz, "Bron", "Trójząb Posejdona z Bałtyku", 250, 175, 0, 0, 90, 22); break;
                    case "5": Kup(gracz, "Bron", "Smocza Pika", 360, 245, 0, 0, 60, 25); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaLuki(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- ŁUKI ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Proca z gumy od majtek (Atk:20 Kryt:15% Mana:5) - 35g");
                Console.WriteLine("2. Krótki łuk myśliwski (Atk:50 Kryt:20% Mana:15) - 75g");
                Console.WriteLine("3. Długi łuk z cisu (Atk:95 Kryt:28% Mana:30) - 140g");
                Console.WriteLine("4. Refleksyjny łuk elfów (Atk:150 Kryt:35% Mana:75) - 240g");
                Console.WriteLine("5. Łuk z kości smoka (Atk:230 Kryt:45% Mana:100) - 370g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Bron", "Proca z gumy od majtek", 35, 20, 0, 0, 5, 15); break;
                    case "2": Kup(gracz, "Bron", "Krótki łuk myśliwski", 75, 50, 0, 0, 15, 20); break;
                    case "3": Kup(gracz, "Bron", "Długi łuk z cisu", 140, 95, 0, 0, 30, 28); break;
                    case "4": Kup(gracz, "Bron", "Refleksyjny łuk elfów", 240, 150, 0, 0, 75, 35); break;
                    case "5": Kup(gracz, "Bron", "Łuk z kości smoka", 370, 230, 0, 0, 100, 45); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaLaski(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- LASKI ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Sękaty patyk (Atk:15 Kryt:5% Mana:50) - 40g");
                Console.WriteLine("2. Różdżka ucznia (Atk:40 Kryt:10% Mana:110) - 85g");
                Console.WriteLine("3. Kostur ognia (Atk:85 Kryt:15% Mana:180) - 165g");
                Console.WriteLine("4. Laska Sołtysa (Atk:130 Kryt:25% Mana:260) - 270g");
                Console.WriteLine("5. Berło Arcymaga (Atk:190 Kryt:20% Mana:400) - 410g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Bron", "Sękaty patyk", 40, 15, 0, 0, 50, 5); break;
                    case "2": Kup(gracz, "Bron", "Różdżka ucznia", 85, 40, 0, 0, 110, 10); break;
                    case "3": Kup(gracz, "Bron", "Kostur ognia", 165, 85, 0, 0, 180, 15); break;
                    case "4": Kup(gracz, "Bron", "Laska Sołtysa", 270, 130, 0, 0, 260, 25); break;
                    case "5": Kup(gracz, "Bron", "Berło Arcymaga", 410, 190, 0, 0, 400, 20); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void KategoriaArtefakty(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("--- ARTEFAKTY ---");
                PokazZloto(gracz);
                Console.WriteLine("1. Kamień z Jeleniej Góry (Atk:10 Def:15 HP:30 Mana:20) - 60g");
                Console.WriteLine("2. Złoty łańcuch Janusza (Atk:40 Def:90 HP:200 Mana:50) - 280g");
                Console.WriteLine("3. Pierścień regeneracji (Atk:5 Def:25 HP:120 Mana:80) - 140g");
                Console.WriteLine("4. Oko białego smoka (Atk:110 Def:80 HP:150 Mana:250) - 450g");
                Console.WriteLine("5. Amulet krwawego księżyca (Atk:65 Def:10 HP:50 Mana:150) - 210g");
                Console.WriteLine("6. Totem Nieśmiertelności (Atk:80 Def:150 HP:400 Mana:200) - 600g");
                Console.WriteLine("0. Powrót");
                Console.Write("\nCo chcesz kupić: ");
                string w = Console.ReadLine();

                if (w == "0") { wMenu = false; continue; }

                switch (w)
                {
                    case "1": Kup(gracz, "Artefakt", "Kamień z Jeleniej Góry", 60, 10, 15, 30, 20, 0); break;
                    case "2": Kup(gracz, "Artefakt", "Złoty łańcuch Janusza", 280, 40, 90, 200, 50, 0); break;
                    case "3": Kup(gracz, "Artefakt", "Pierścień regeneracji", 140, 5, 25, 120, 80, 0); break;
                    case "4": Kup(gracz, "Artefakt", "Oko białego smoka", 450, 110, 80, 150, 250, 0); break;
                    case "5": Kup(gracz, "Artefakt", "Amulet krwawego księżyca", 210, 65, 10, 50, 150, 0); break;
                    case "6": Kup(gracz, "Artefakt", "Totem Nieśmiertelności", 600, 80, 150, 400, 200, 0); break;
                    default: Console.WriteLine("Nie ma takiej opcji."); break;
                }
                Console.WriteLine("\nNaciśnij dowolny klawisz...");
                Console.ReadKey();
            }
        }

        static void MenuZbroja(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("=== ZBROJA ===");
                Console.WriteLine("1. Hełmy");
                Console.WriteLine("2. Klata (Napierśniki)");
                Console.WriteLine("3. Spodnie");
                Console.WriteLine("4. Buty");
                Console.WriteLine("0. Powrót");
                Console.Write("\nWybierz element zbroi: ");

                switch (Console.ReadLine())
                {
                    case "1": KategoriaHelmy(gracz); break;
                    case "2": KategoriaNapiersniki(gracz); break;
                    case "3": KategoriaSpodnie(gracz); break;
                    case "4": KategoriaButy(gracz); break;
                    case "0": wMenu = false; break;
                    default:
                        Console.WriteLine("Nieprawidłowy wybór.");
                        Console.ReadKey();
                        break;
                }
            }
        }

        static void MenuBronie(bohater gracz)
        {
            bool wMenu = true;
            while (wMenu)
            {
                Console.Clear();
                Console.WriteLine("=== BRONIE ===");
                Console.WriteLine("1. Miecze");
                Console.WriteLine("2. Włócznie");
                Console.WriteLine("3. Łuki");
                Console.WriteLine("4. Laski");
                Console.WriteLine("0. Powrót");
                Console.Write("\nWybierz typ broni: ");

                switch (Console.ReadLine())
                {
                    case "1": KategoriaMiecze(gracz); break;
                    case "2": KategoriaWlocznie(gracz); break;
                    case "3": KategoriaLuki(gracz); break;
                    case "4": KategoriaLaski(gracz); break;
                    case "0": wMenu = false; break;
                    default:
                        Console.WriteLine("Nieprawidłowy wybór.");
                        Console.ReadKey();
                        break;
                }
            }
        }

        static void Kowal(bohater gracz)
        {
            bool wKuzni = true;
            while (wKuzni)
            {
                Console.Clear();
                Console.WriteLine("========================================================================================================================");
                Console.WriteLine("                                                  KUŹNIA U KOWALA                                                       ");
                Console.WriteLine("========================================================================================================================\n");

                Console.WriteLine($"Witaj {gracz.nick}, zaszedłeś do kowala. Zapraszamy do rozejrzenia się po sklepie.");
                PokazZloto(gracz);

                Console.WriteLine("1. Zbroja");
                Console.WriteLine("2. Bronie");
                Console.WriteLine("3. Artefakty");
                Console.WriteLine("0. Wyjdź z kuźni");
                Console.Write("\nWybierz kategorię: ");

                switch (Console.ReadLine())
                {
                    case "1": MenuZbroja(gracz); break;
                    case "2": MenuBronie(gracz); break;
                    case "3": KategoriaArtefakty(gracz); break;
                    case "0":
                        wKuzni = false;
                        Console.WriteLine("Opuszczasz kuźnię.");
                        break;
                    default:
                        Console.WriteLine("Nieprawidłowy wybór.");
                        Console.ReadKey();
                        break;
                }
            }
        }

        // =====================================================================
        //                       SKLEP Z MIKSTURAMI
        // =====================================================================
        static void Mikstury(bohater gracz)
        {
            bool wSklepie = true;
            while (wSklepie)
            {
                Console.Clear();
                Console.WriteLine("===================================");
                Console.WriteLine("SKLEP Z MIKSTURAMI");
                Console.WriteLine("===================================");
                Console.WriteLine($"Twoje złoto: {gracz.zloto}");
                Console.WriteLine("-----------------------------------");
                Console.WriteLine($"1. Mikstura leczenia (+30 HP) --- 10 złota [Posiadasz: {gracz.mikstury.Leczenie}]");
                Console.WriteLine($"2. Mikstura siły (+25% Ataku) --- 25 złota [Posiadasz: {gracz.mikstury.Sila}]");
                Console.WriteLine($"3. Mikstura szybkości (+25% Uniku) --- 25 złota [Posiadasz: {gracz.mikstury.Szybkosc}]");
                Console.WriteLine($"4. Mikstura defensywy (+25% Def) --- 25 złota [Posiadasz: {gracz.mikstury.Defensywa}]");
                Console.WriteLine("5. Wyjdź ze sklepu");
                Console.WriteLine("-----------------------------------");
                Console.Write("Co chcesz kupić: ");

                string wybor3 = Console.ReadLine();

                if (wybor3 == "5")
                {
                    wSklepie = false;
                    Console.WriteLine("Opuszczasz sklep.");
                    break;
                }

                if (wybor3 == "1" || wybor3 == "2" || wybor3 == "3" || wybor3 == "4")
                {
                    Console.Write("Ile chcesz ich kupić? ");

                    if (!int.TryParse(Console.ReadLine(), out int ilosc) || ilosc <= 0)
                    {
                        Console.WriteLine("Podaj poprawną liczbę większą od zera!");
                        Console.ReadKey();
                        continue;
                    }

                    int cenaJednostkowa = (wybor3 == "1") ? 10 : 25;
                    int kosztCalkowity = cenaJednostkowa * ilosc;

                    if (gracz.zloto >= kosztCalkowity)
                    {
                        gracz.zloto -= kosztCalkowity;

                        switch (wybor3)
                        {
                            case "1": gracz.mikstury.Leczenie += ilosc; break;
                            case "2": gracz.mikstury.Sila += ilosc; break;
                            case "3": gracz.mikstury.Szybkosc += ilosc; break;
                            case "4": gracz.mikstury.Defensywa += ilosc; break;
                        }

                        ZapisGry.Zapisz(gracz);
                        Console.ForegroundColor = ConsoleColor.Green;
                        Console.WriteLine($"Kupiono {ilosc} szt. za {kosztCalkowity} złota!");
                        Console.ResetColor();
                    }
                    else
                    {
                        Console.ForegroundColor = ConsoleColor.Red;
                        Console.WriteLine($"Nie masz wystarczająco złota! Brakuje Ci {kosztCalkowity - gracz.zloto} złota.");
                        Console.ResetColor();
                    }
                    Console.WriteLine("Naciśnij dowolny klawisz...");
                    Console.ReadKey();
                }
                else
                {
                    Console.WriteLine("Nieprawidłowy wybór. Wybierz opcję od 1 do 5.");
                    Console.ReadKey();
                }
            }
        }

        static void DzielnicaSklepowa(bohater gracz)
        {
            bool wDzielnicy = true;
            while (wDzielnicy)
            {
                Console.Clear();
                Console.WriteLine("========================================");
                Console.WriteLine("          DZIELNICA SKLEPOWA            ");
                Console.WriteLine("========================================");
                PokazZloto(gracz);
                Console.WriteLine("1. Kuźnia u Kowala (Zbroja, Bronie, Artefakty)");
                Console.WriteLine("2. Sklep z Miksturami");
                Console.WriteLine("0. Wróć do HUBu");
                Console.Write("\nTwój wybór: ");

                switch (Console.ReadLine())
                {
                    case "1": Kowal(gracz); break;
                    case "2": Mikstury(gracz); break;
                    case "0": wDzielnicy = false; break;
                    default:
                        Console.WriteLine("Nieprawidłowy wybór.");
                        Console.ReadKey();
                        break;
                }
            }
        }

        // =====================================================================
        //                              HUB
        // =====================================================================
        static void Hub(bohater gracz)
        {
            bool wHubie = true;
            while (wHubie && gracz.CzyZyje())
            {
                Console.WriteLine("\n========================================");
                Console.WriteLine("                  HUB                   ");
                Console.WriteLine("========================================");
                Console.WriteLine($"Gracz: {gracz.nick} | LVL: {gracz.level} | HP: {gracz.HP}/{gracz.BazoweMaxHP} | Złoto: {gracz.zloto}");
                Console.WriteLine("----------------------------------------");
                Console.WriteLine("1. Idź do lochów");
                Console.WriteLine("2. Porozmawiaj z Gregiem");
                Console.WriteLine("3. Porozmawiaj z Wiedźmą (od 15 poziomu)");
                Console.WriteLine("4. Statystyki postaci i ekwipunek");
                Console.WriteLine("5. Przejście do dzielnicy sklepowej");
                Console.WriteLine("6. Zapisz i wyjdź z gry");
                Console.WriteLine("7. Usuń konto");
                Console.WriteLine("----------------------------------------");
                Console.Write("Twój wybór: ");

                string wybor = Console.ReadLine();

                if (wybor == "1")
                {
                    Console.WriteLine("\nWchodzisz do lochów. Co chcesz zrobić?");
                    Console.WriteLine("1. Poluj na ghoule");
                    Console.WriteLine("2. Zawalcz z BOSS'em BERU (od 10 poziomu)");
                    Console.WriteLine("3. Poluj na martwych rycerzy (od 15 poziomu)");
                    Console.WriteLine("4. Zawalcz z Dowódcą Rycerzy (od 30 poziomu)");
                    Console.WriteLine("5. Wróć do HUBu");
                    Console.Write("Twój wybór: ");
                    string wyborLoch = Console.ReadLine();

                    if (wyborLoch == "1")
                    {
                        if (gracz.ZabiteDowolneGhoule >= 100)
                        {
                            Console.WriteLine("\nCZY CHCESZ ZAWALCZYC Z \"BERU\"?");
                            Console.WriteLine("1. Tak");
                            Console.WriteLine("2. Nie, chcę dalej polować na ghoule");
                            Console.Write("Twój wybór: ");
                            string wyborBoss = Console.ReadLine();

                            if (wyborBoss == "1")
                            {
                                WalkaZBossem(gracz);
                            }
                            else
                            {
                                spawnerGhouli(gracz);
                            }
                        }
                        else
                        {
                            spawnerGhouli(gracz);
                        }
                    }
                    else if (wyborLoch == "2")
                    {
                        if (gracz.level >= 10)
                        {
                            WalkaZBossem(gracz);
                        }
                        else
                        {
                            Console.ForegroundColor = ConsoleColor.Red;
                            Console.WriteLine($"\nMusisz mieć minimum 10 poziom, aby wyzwać BOSS'a! (Twój poziom: {gracz.level})");
                            Console.ResetColor();
                        }
                    }
                    else if (wyborLoch == "3")
                    {
                        if (gracz.level >= 15)
                        {
                            SpawnerRyczerzy(gracz);
                        }
                        else
                        {
                            Console.ForegroundColor = ConsoleColor.Red;
                            Console.WriteLine($"\nMusisz mieć minimum 15 poziom, aby walczyć z martwymi rycerzami! (Twój poziom: {gracz.level})");
                            Console.ResetColor();
                        }
                    }
                    else if (wyborLoch == "4")
                    {
                        if (gracz.level >= 30)
                        {
                            DowodcaRycerzy(gracz);
                        }
                        else
                        {
                            Console.ForegroundColor = ConsoleColor.Red;
                            Console.WriteLine($"\nMusisz mieć minimum 30 poziom, aby wyzwać Dowódcę! (Twój poziom: {gracz.level})");
                            Console.ResetColor();
                        }
                    }
                }
                else if (wybor == "2")
                {
                    Console.WriteLine();
                    rozmawiajZGriegiem(gracz);
                }
                else if (wybor == "3")
                {
                    Console.WriteLine();
                    Wiedzma(gracz);
                }
                else if (wybor == "4")
                {
                    PokazStatystyki(gracz);
                }
                else if (wybor == "5")
                {
                    DzielnicaSklepowa(gracz);
                }
                else if (wybor == "6")
                {
                    ZapisGry.Zapisz(gracz);
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine("\nGra została zapisana. Do zobaczenia!");
                    Console.ResetColor();
                    wHubie = false;
                }
                else if (wybor == "7")
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.Write("\nCzy na pewno chcesz trwale usunąć zapis gry? (1. Tak / 2. Nie): ");
                    Console.ResetColor();
                    if (Console.ReadLine() == "1")
                    {
                        ZapisGry.UsunZapis();
                        Console.WriteLine("Konto zostało usunięte. Zamykanie gry...");
                        wHubie = false;
                    }
                }
                else
                {
                    Console.WriteLine("Nieprawidłowy wybór.");
                }
            }
        }

        // =====================================================================
        //                           RESET LICZNIKÓW
        // =====================================================================
        static void ResetujLiczniki(bohater gracz)
        {
            gracz.ZabiteSlabeGhoule = 0;
            gracz.ZabiteGhoule = 0;
            gracz.ZabiteSilneGhoule = 0;
        }

        static void ResetujLicznikiRycerzy(bohater gracz)
        {
            gracz.ZabiciUpadliRycerze = 0;
            gracz.ZabiciRycerzePrzysiegi = 0;
            gracz.ZabiciPaladyni = 0;
        }
        static void ResetujLicznikiZombie(bohater gracz)
        {
            gracz.ZabiciRezonatorzy = 0;
            gracz.ZabiciZroslacy = 0;
            gracz.ZabiciSkoczcy = 0;
        }

        // =====================================================================
        //                           SPAWNER GHOULI
        // =====================================================================
        static void spawnerGhouli(bohater gracz)
        {
            if (gracz.level < 5)
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine("\nTrzymaj gardę graczu, ten teren jest opanowany przez ghoule, które mogą być dla ciebie śmiertelne!");
                Console.ResetColor();
            }
            else
            {
                Console.WriteLine("\nWchodzisz na teren opanowany przez Ghoule.");
            }

            bool chec = true;
            while (gracz.CzyZyje() && chec)
            {
                int typGhoula = losuj.Next(1, 4);
                Przeciwnik ghoul = new Przeciwnik();

                if (typGhoula == 1)
                {
                    ghoul.Nazwa = "Słaby ghoul";
                    ghoul.Level = 1;
                    ghoul.HP = 30;
                    ghoul.Atak = 3;
                    ghoul.NagrodaXP = 15;
                    ghoul.NagrodaZloto = 2;
                    ghoul.Kolor = "bialy";
                }
                else if (typGhoula == 2)
                {
                    ghoul.Nazwa = "Ghoul";
                    ghoul.Level = 2;
                    ghoul.HP = 50;
                    ghoul.Atak = 5;
                    ghoul.NagrodaXP = 25;
                    ghoul.NagrodaZloto = 4;
                    ghoul.Kolor = "zielony";
                }
                else
                {
                    ghoul.Nazwa = "Silny Ghoul";
                    ghoul.Level = 3;
                    ghoul.HP = 75;
                    ghoul.Atak = 8;
                    ghoul.NagrodaXP = 40;
                    ghoul.NagrodaZloto = 8;
                    ghoul.Kolor = "czerwony";
                }

                Console.WriteLine("=====================================================================");
                Kolory($"\nZa ściany nagle wyłania się: {ghoul.Nazwa} (LVL: {ghoul.Level}, HP: {ghoul.HP})", ghoul.Kolor);
                Console.WriteLine("=====================================================================");

                int atakPrzedWalka = gracz.CalkowityAtak;
                int defensywaPrzedWalka = gracz.defensywa;
                int szansaUniku = 50;
                bool uciekl = false;

                while (gracz.CzyZyje() && ghoul.CzyZyje())
                {
                    Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Atak: {gracz.CalkowityAtak} | Def: {gracz.defensywa} | Unik: {szansaUniku}%");
                    Console.WriteLine("Wybierz akcję:");
                    Console.WriteLine("1. Atakuj mieczem");
                    Console.WriteLine("2. Uciekaj");
                    Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                    Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                    Console.WriteLine($"5. Wypij miksturę defensywy [Posiadasz: {gracz.mikstury.Defensywa}]");
                    Console.WriteLine($"6. Wypij miksturę szybkości [Posiadasz: {gracz.mikstury.Szybkosc}]");
                    Console.WriteLine("7. Statystyki");
                    Console.WriteLine("8. Zapisz i wyjdź z gry");

                    string wybor = Console.ReadLine();

                    if (wybor == "1")
                    {
                        int zadaneObrazenia = ObliczAtakGracza(gracz, out bool czyKrytyk);
                        if (gracz.klasa == "Mag")
                        {
                            zadaneObrazenia = Math.Max(1, zadaneObrazenia / 2);
                        }

                        ghoul.HP -= zadaneObrazenia;
                        int wyswietlaneHPGhoula = Math.Max(0, ghoul.HP);

                        if (czyKrytyk)
                        {
                            Console.ForegroundColor = ConsoleColor.Yellow;
                            Console.Write("KRYTYK! (1.5x) ");
                            Console.ResetColor();
                        }
                        Console.WriteLine($"Atakujesz! {ghoul.Nazwa} obrywa za {zadaneObrazenia} obr. (Zostało mu {wyswietlaneHPGhoula} HP)");

                        if (ghoul.CzyZyje())
                        {
                            if (losuj.Next(1, 101) > szansaUniku)
                            {
                                int otrzymaneObrazenia = ObliczObrazenia(ghoul.Atak, gracz.defensywa);
                                int zablokowane = ghoul.Atak - otrzymaneObrazenia;

                                gracz.HP -= otrzymaneObrazenia;
                                int wyswietlaneHPGracza = Math.Max(0, gracz.HP);

                                if (zablokowane > 0)
                                    Console.WriteLine($"{ghoul.Nazwa} kontratakuje za {otrzymaneObrazenia} obr. (zablokowano {zablokowane} obr.)! Twoje HP: {wyswietlaneHPGracza}");
                                else
                                    Console.WriteLine($"{ghoul.Nazwa} kontratakuje za {otrzymaneObrazenia} obr.! Twoje HP: {wyswietlaneHPGracza}");
                            }
                            else
                            {
                                Console.WriteLine("Uniknąłeś ataku!");
                            }
                        }
                    }
                    else if (wybor == "2")
                    {
                        Console.WriteLine("Uciekasz w popłochu!");
                        uciekl = true;
                        break;
                    }
                    else if (wybor == "3")
                    {
                        if (gracz.mikstury.Sila > 0)
                        {
                            gracz.mikstury.Sila--;
                            gracz.CalkowityAtak += (int)(gracz.CalkowityAtak * 0.25);
                            Console.WriteLine($"Czujesz się jakby silniej. Twój atak wzrósł do {gracz.CalkowityAtak}!");
                        }
                        else
                        {
                            Console.WriteLine("Brak mikstur siły!");
                        }
                    }
                    else if (wybor == "4")
                    {
                        if (gracz.mikstury.Leczenie > 0)
                        {
                            gracz.mikstury.Leczenie--;
                            gracz.HP = Math.Min(gracz.BazoweMaxHP, gracz.HP + 30);

                            Console.Write("Pijesz potkę, która daje ci ");
                            Console.ForegroundColor = ConsoleColor.Green;
                            Console.Write("+30 HP! ");
                            Console.ResetColor();
                            Console.WriteLine($"Twoje HP: {gracz.HP}/{gracz.BazoweMaxHP}");
                        }
                        else
                        {
                            gracz.HP -= 5;
                            int wyswietlaneHPGracza = Math.Max(0, gracz.HP);
                            Console.WriteLine($"Skończyły ci się potki! Będąc zajęty szukaniem, ghoul cię atakuje za 5 HP. Twoje HP: {wyswietlaneHPGracza}");
                        }
                    }
                    else if (wybor == "5")
                    {
                        if (gracz.mikstury.Defensywa > 0)
                        {
                            gracz.mikstury.Defensywa--;
                            int bonusDef = Math.Max(200, (int)(gracz.defensywa * 0.25));
                            gracz.defensywa += bonusDef;
                            double aktualnaRedukcja = PobierzRedukcjeObrony(gracz.defensywa) * 100.0;

                            Console.ForegroundColor = ConsoleColor.Cyan;
                            Console.WriteLine($"Wypijasz miksturę defensywy! Twoja obrona wzrosła o +{bonusDef} do {gracz.defensywa} (Redukcja: {aktualnaRedukcja:F1}%)!");
                            Console.ResetColor();
                        }
                        else
                        {
                            Console.WriteLine("Brak mikstur defensywy!");
                        }
                    }
                    else if (wybor == "6")
                    {
                        if (gracz.mikstury.Szybkosc > 0)
                        {
                            gracz.mikstury.Szybkosc--;
                            szansaUniku = Math.Min(85, szansaUniku + 25);
                            Console.ForegroundColor = ConsoleColor.Cyan;
                            Console.WriteLine($"Wypijasz miksturę szybkości! Twoja szansa na unik wzrosła do {szansaUniku}%!");
                            Console.ResetColor();
                        }
                        else
                        {
                            Console.WriteLine("Brak mikstur szybkości!");
                        }
                    }
                    else if (wybor == "7")
                    {
                        PokazStatystyki(gracz);
                    }
                    else if (wybor == "8")
                    {
                        gracz.CalkowityAtak = atakPrzedWalka;
                        gracz.defensywa = defensywaPrzedWalka;
                        ZapisGry.Zapisz(gracz);
                        Console.WriteLine("\nKoniec gry, Dziękujemy za granie!");
                        Environment.Exit(0);
                    }
                    else
                    {
                        Console.WriteLine("To nie jest możliwe.");
                    }
                }

                gracz.CalkowityAtak = atakPrzedWalka;
                gracz.defensywa = defensywaPrzedWalka;

                if (!gracz.CzyZyje())
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nUmarłeś...");
                    Console.ResetColor();
                    Console.WriteLine("Może następnym razem się uda.");
                    return;
                }
                else if (!ghoul.CzyZyje())
                {
                    Console.WriteLine("\n========================================");
                    gracz.xp += ghoul.NagrodaXP;
                    gracz.zloto += ghoul.NagrodaZloto;
                    gracz.ZabiteDowolneGhoule++;
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine($"Pokonałeś Ghoula! Zdobywasz {ghoul.NagrodaXP} XP oraz {ghoul.NagrodaZloto} złota.");
                    Console.ResetColor();

                    if (ghoul.Nazwa == "Słaby ghoul") gracz.ZabiteSlabeGhoule++;
                    else if (ghoul.Nazwa == "Ghoul") gracz.ZabiteGhoule++;
                    else if (ghoul.Nazwa == "Silny Ghoul") gracz.ZabiteSilneGhoule++;

                    if (gracz.AktywnyQuestGrega == 1)
                        Console.WriteLine($"Postęp zadania (1/5): {gracz.ZabiteSlabeGhoule}/3 Słabych ghouli.");
                    else if (gracz.AktywnyQuestGrega == 2)
                        Console.WriteLine($"Postęp zadania (2/5): Słabe {gracz.ZabiteSlabeGhoule}/1 | Zwykłe {gracz.ZabiteGhoule}/1 | Silne {gracz.ZabiteSilneGhoule}/1");
                    else if (gracz.AktywnyQuestGrega == 3)
                        Console.WriteLine($"Postęp zadania (3/5): Słabe {gracz.ZabiteSlabeGhoule}/1 | Zwykłe {gracz.ZabiteGhoule}/2 | Silne {gracz.ZabiteSilneGhoule}/3");
                    else if (gracz.AktywnyQuestGrega == 4)
                        Console.WriteLine($"Postęp zadania (4/5): Zwykłe {gracz.ZabiteGhoule}/5 | Silne {gracz.ZabiteSilneGhoule}/5");
                    else if (gracz.AktywnyQuestGrega == 5)
                        Console.WriteLine($"Postęp zadania (5/5): Słabe {gracz.ZabiteSlabeGhoule}/10 | Zwykłe {gracz.ZabiteGhoule}/10 | Silne {gracz.ZabiteSilneGhoule}/10");

                    SprawdzAwans(gracz);
                    ZapisGry.Zapisz(gracz);
                    Console.WriteLine("========================================");
                }

                Console.WriteLine("\nCzy chcesz dalej walczyć?\t1. Tak | 2. Wróć do HUBu");
                string wybor2 = Console.ReadLine();

                if (wybor2 == "2")
                {
                    if (gracz.level < 5)
                    {
                        Console.WriteLine("Niestety, dopóki nie wbijesz lvl 5, nie możemy ci pozwolić wyjść.");
                        if (gracz.mikstury.Leczenie == 0 && !uciekl)
                        {
                            Console.WriteLine("Widzę, że nie masz mikstur, trzymaj jedną na leczenie!");
                            gracz.mikstury.Leczenie += 1;
                            ZapisGry.Zapisz(gracz);
                        }
                    }
                    else
                    {
                        Console.WriteLine("Opuszczasz teren opanowany przez ghoule i wracasz do HUBu.");
                        chec = false;
                    }
                }
            }
        }

        // =====================================================================
        //                           WALKA Z BOSSEM
        // =====================================================================

        static void WalkaZBossem(bohater gracz)
        {
            Przeciwnik boss = new Przeciwnik
            {
                Nazwa = "BERU",
                Level = 10,
                HP = 300,
                Atak = 22,
                NagrodaXP = 250,
                NagrodaZloto = 150,
                Kolor = "czerwony"
            };

            Console.WriteLine("\n========================================");
            Kolory($"Otwierają się wrota i widzisz BOSS'a : {boss.Nazwa} (LVL: {boss.Level}, HP: {boss.HP})", boss.Kolor);
            Console.WriteLine("========================================");

            int atakPrzedWalka = gracz.CalkowityAtak;
            int defensywaPrzedWalka = gracz.defensywa;
            bool pierwszyAtak = true;
            bool aktywnaSzybkosc = false;

            if (gracz.level < 20)
            {
                Console.WriteLine("Przestraszyłeś się BOSS'a przez co bijesz o 25% słabiej");
                gracz.CalkowityAtak = (int)(atakPrzedWalka * 0.75);
            }

            while (gracz.CzyZyje() && boss.CzyZyje())
            {
                int wyswietlaneHPBossa = Math.Max(0, boss.HP);
                Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Atak: {gracz.CalkowityAtak} | Def: {gracz.defensywa}");
                Console.WriteLine($"{boss.Nazwa} HP: {wyswietlaneHPBossa}");
                Console.WriteLine("Wybierz akcję:");
                Console.WriteLine("1. Atakuj mieczem");
                Console.WriteLine("2. Uciekaj do HUBu");
                Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                Console.WriteLine($"5. Wypij miksturę defensywy [Posiadasz: {gracz.mikstury.Defensywa}]");
                Console.WriteLine($"6. Wypij miksturę szybkości [Posiadasz: {gracz.mikstury.Szybkosc}]");
                Console.WriteLine("7. Statystyki");

                string wybor = Console.ReadLine();
                if (wybor == "1")
                {
                    if (gracz.level < 30 && pierwszyAtak)
                    {
                        Console.WriteLine("Pudłujesz całkowicie pierwsze uderzenie");
                        pierwszyAtak = false;
                    }
                    else
                    {
                        int zadaneObrazenia = ObliczAtakGracza(gracz, out bool czyKrytyk);
                        boss.HP -= zadaneObrazenia;
                        wyswietlaneHPBossa = Math.Max(0, boss.HP);

                        if (czyKrytyk)
                        {
                            Console.ForegroundColor = ConsoleColor.Yellow;
                            Console.Write("KRYTYK! (1.5x) ");
                            Console.ResetColor();
                        }
                        Console.WriteLine($"Uderzasz BOSS'a {boss.Nazwa} za {zadaneObrazenia} obr! Zostało mu {wyswietlaneHPBossa} HP");
                    }

                    if (boss.CzyZyje())
                    {
                        int szansaNaUnik = aktywnaSzybkosc ? 65 : 33;
                        if (losuj.Next(1, 101) > szansaNaUnik)
                        {
                            int otrzymaneObrazenia = ObliczObrazenia(boss.Atak, gracz.defensywa);
                            int zablokowane = boss.Atak - otrzymaneObrazenia;

                            gracz.HP -= otrzymaneObrazenia;
                            int wyswietlaneHPGracza = Math.Max(0, gracz.HP);

                            if (zablokowane > 0)
                                Console.WriteLine($"{boss.Nazwa} kontratakuje za {otrzymaneObrazenia} obr. (zablokowano {zablokowane} obr.)! Twoje HP: {wyswietlaneHPGracza}");
                            else
                                Console.WriteLine($"{boss.Nazwa} kontratakuje za {otrzymaneObrazenia} obr.! Twoje HP: {wyswietlaneHPGracza}");
                        }
                        else
                        {
                            Console.WriteLine("Uniknąłeś ciosu BOSS'a!");
                        }
                    }
                }
                else if (wybor == "2")
                {
                    Console.WriteLine("Obsrałeś Gacie uciekasz do HUBa");
                    gracz.CalkowityAtak = atakPrzedWalka;
                    gracz.defensywa = defensywaPrzedWalka;
                    return;
                }
                else if (wybor == "3")
                {
                    if (gracz.mikstury.Sila > 0)
                    {
                        gracz.mikstury.Sila--;
                        gracz.CalkowityAtak += (int)(gracz.CalkowityAtak * 0.25);
                        Console.WriteLine($"Czujesz się jakby silniej. Twój atak wzrósł do {gracz.CalkowityAtak}!");
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur siły!");
                    }
                }
                else if (wybor == "4")
                {
                    if (gracz.mikstury.Leczenie > 0)
                    {
                        gracz.mikstury.Leczenie--;
                        gracz.HP = Math.Min(gracz.BazoweMaxHP, gracz.HP + 30);

                        Console.Write("Pijesz potkę, która daje ci ");
                        Console.ForegroundColor = ConsoleColor.Green;
                        Console.Write("+30 HP! ");
                        Console.ResetColor();
                        Console.WriteLine($"Twoje HP: {gracz.HP}/{gracz.BazoweMaxHP}");
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur leczenia!");
                    }
                }
                else if (wybor == "5")
                {
                    if (gracz.mikstury.Defensywa > 0)
                    {
                        gracz.mikstury.Defensywa--;
                        int bonusDef = Math.Max(200, (int)(gracz.defensywa * 0.25));
                        gracz.defensywa += bonusDef;
                        double aktualnaRedukcja = PobierzRedukcjeObrony(gracz.defensywa) * 100.0;

                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.WriteLine($"Wypijasz miksturę defensywy! Twoja obrona wzrosła o +{bonusDef} do {gracz.defensywa} (Redukcja: {aktualnaRedukcja:F1}%)!");
                        Console.ResetColor();
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur defensywy!");
                    }
                }
                else if (wybor == "6")
                {
                    if (gracz.mikstury.Szybkosc > 0)
                    {
                        gracz.mikstury.Szybkosc--;
                        aktywnaSzybkosc = true;
                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.WriteLine("Wypijasz miksturę szybkości! Twoja szansa na unik wzrosła do 65% na czas tej walki!");
                        Console.ResetColor();
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur szybkości!");
                    }
                }
                else if (wybor == "7")
                {
                    PokazStatystyki(gracz);
                }
                else
                {
                    Console.WriteLine("To nie jest możliwe.");
                }
            }

            gracz.CalkowityAtak = atakPrzedWalka;
            gracz.defensywa = defensywaPrzedWalka;

            if (!gracz.CzyZyje())
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"\nUmarłeś w walce z {boss.Nazwa}...");
                Console.ResetColor();
            }
            else if (!boss.CzyZyje())
            {
                Console.WriteLine("\n========================================");
                gracz.xp += boss.NagrodaXP;
                gracz.zloto += boss.NagrodaZloto;
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine($"Pokonałeś BOSS'a {boss.Nazwa}! Zdobywasz {boss.NagrodaXP} XP oraz {boss.NagrodaZloto} złota.");
                Console.ResetColor();
                SprawdzAwans(gracz);
                ZapisGry.Zapisz(gracz);
                Console.WriteLine("========================================");
            }
        }

        // =====================================================================
        //                          SPAWNER RYCERZY
        // =====================================================================
        static void SpawnerRyczerzy(bohater gracz)
        {
            if (gracz.level < 25)
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine("\nUWAŻAJ, ten teren jest opanowany przez martwych Rycerzy, którzy są jednymi z najśmiertelniejszych mobów dla nowych graczy!");
                Console.ResetColor();
            }
            else
            {
                Console.WriteLine("\nWchodzisz na teren opanowany przez martwych Rycerzy.");
            }

            bool chec = true;
            while (gracz.CzyZyje() && chec)
            {
                int typRycerza = losuj.Next(1, 4);
                Przeciwnik Rycerz = new Przeciwnik();

                if (typRycerza == 1)
                {
                    Rycerz.Nazwa = "Upadły rycerz";
                    Rycerz.Level = 15;
                    Rycerz.HP = 300;
                    Rycerz.Atak = 40;
                    Rycerz.NagrodaXP = 75;
                    Rycerz.NagrodaZloto = 15;
                    Rycerz.Kolor = "bialy";
                }
                else if (typRycerza == 2)
                {
                    Rycerz.Nazwa = "Rycerz Przysięgi";
                    Rycerz.Level = 20;
                    Rycerz.HP = 450;
                    Rycerz.Atak = 60;
                    Rycerz.NagrodaXP = 100;
                    Rycerz.NagrodaZloto = 25;
                    Rycerz.Kolor = "zielony";
                }
                else
                {
                    Rycerz.Nazwa = "Paladyn";
                    Rycerz.Level = 25;
                    Rycerz.HP = 750;
                    Rycerz.Atak = 75;
                    Rycerz.NagrodaXP = 150;
                    Rycerz.NagrodaZloto = 40;
                    Rycerz.Kolor = "czerwony";
                }

                Console.WriteLine("=====================================================================");
                Kolory($"\nNagle z gleby wygrzebuje się: {Rycerz.Nazwa} (LVL: {Rycerz.Level}, HP: {Rycerz.HP})", Rycerz.Kolor);
                Console.WriteLine("=====================================================================");

                int atakPrzedWalka = gracz.CalkowityAtak;
                int defensywaPrzedWalka = gracz.defensywa;
                bool aktywnaSzybkosc = false;

                while (gracz.CzyZyje() && Rycerz.CzyZyje())
                {
                    Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Atak: {gracz.CalkowityAtak} | Def: {gracz.defensywa}");
                    Console.WriteLine("Wybierz akcję:");
                    Console.WriteLine("1. Atakuj mieczem");
                    Console.WriteLine("2. Uciekaj");
                    Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                    Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                    Console.WriteLine($"5. Wypij miksturę defensywy [Posiadasz: {gracz.mikstury.Defensywa}]");
                    Console.WriteLine($"6. Wypij miksturę szybkości [Posiadasz: {gracz.mikstury.Szybkosc}]");
                    Console.WriteLine("7. Statystyki");
                    Console.WriteLine("8. Zapisz i wyjdź z gry");

                    string wybor = Console.ReadLine();

                    if (wybor == "1")
                    {
                        int zadaneObrazenia = ObliczAtakGracza(gracz, out bool czyKrytyk);
                        Rycerz.HP -= zadaneObrazenia;
                        int wyswietlaneHPRycerza = Math.Max(0, Rycerz.HP);

                        if (czyKrytyk)
                        {
                            Console.ForegroundColor = ConsoleColor.Yellow;
                            Console.Write("KRYTYK! (1.5x) ");
                            Console.ResetColor();
                        }
                        Console.WriteLine($"Machasz mieczem! {Rycerz.Nazwa} obrywa za {zadaneObrazenia} obr. (Zostało mu {wyswietlaneHPRycerza} HP)");

                        if (Rycerz.CzyZyje())
                        {
                            int szansaNaUnik = aktywnaSzybkosc ? 75 : 50;
                            if (losuj.Next(1, 101) > szansaNaUnik)
                            {
                                int otrzymaneObrazenia = ObliczObrazenia(Rycerz.Atak, gracz.defensywa);
                                int zablokowane = Rycerz.Atak - otrzymaneObrazenia;

                                gracz.HP -= otrzymaneObrazenia;
                                int wyswietlaneHPGracza = Math.Max(0, gracz.HP);

                                if (zablokowane > 0)
                                    Console.WriteLine($"{Rycerz.Nazwa} kontratakuje za {otrzymaneObrazenia} obr. (zablokowano {zablokowane} obr.)! Twoje HP: {wyswietlaneHPGracza}");
                                else
                                    Console.WriteLine($"{Rycerz.Nazwa} kontratakuje za {otrzymaneObrazenia} obr.! Twoje HP: {wyswietlaneHPGracza}");
                            }
                            else
                            {
                                Console.WriteLine("Uniknąłeś ataku!");
                            }
                        }
                    }
                    else if (wybor == "2")
                    {
                        Console.WriteLine("Uciekasz w popłochu!");
                        break;
                    }
                    else if (wybor == "3")
                    {
                        if (gracz.mikstury.Sila > 0)
                        {
                            gracz.mikstury.Sila--;
                            gracz.CalkowityAtak += (int)(gracz.CalkowityAtak * 0.25);
                            Console.WriteLine($"Czujesz się jakby silniej. Twój atak wzrósł do {gracz.CalkowityAtak}!");
                        }
                        else
                        {
                            Console.WriteLine("Brak mikstur siły!");
                        }
                    }
                    else if (wybor == "4")
                    {
                        if (gracz.mikstury.Leczenie > 0)
                        {
                            gracz.mikstury.Leczenie--;
                            gracz.HP = Math.Min(gracz.BazoweMaxHP, gracz.HP + 30);

                            Console.Write("Pijesz potkę, która daje ci ");
                            Console.ForegroundColor = ConsoleColor.Green;
                            Console.Write("+30 HP! ");
                            Console.ResetColor();
                            Console.WriteLine($"Twoje HP: {gracz.HP}/{gracz.BazoweMaxHP}");
                        }
                        else
                        {
                            gracz.HP -= 5;
                            int wyswietlaneHPGracza = Math.Max(0, gracz.HP);
                            Console.WriteLine($"Skończyły ci się potki! Będąc zajęty szukaniem, rycerz cię atakuje za 5 HP. Twoje HP: {wyswietlaneHPGracza}");
                        }
                    }
                    else if (wybor == "5")
                    {
                        if (gracz.mikstury.Defensywa > 0)
                        {
                            gracz.mikstury.Defensywa--;
                            int bonusDef = Math.Max(200, (int)(gracz.defensywa * 0.25));
                            gracz.defensywa += bonusDef;
                            double aktualnaRedukcja = PobierzRedukcjeObrony(gracz.defensywa) * 100.0;

                            Console.ForegroundColor = ConsoleColor.Cyan;
                            Console.WriteLine($"Wypijasz miksturę defensywy! Twoja obrona wzrosła o +{bonusDef} do {gracz.defensywa} (Redukcja: {aktualnaRedukcja:F1}%)!");
                            Console.ResetColor();
                        }
                        else
                        {
                            Console.WriteLine("Brak mikstur defensywy!");
                        }
                    }
                    else if (wybor == "6")
                    {
                        if (gracz.mikstury.Szybkosc > 0)
                        {
                            gracz.mikstury.Szybkosc--;
                            aktywnaSzybkosc = true;
                            Console.ForegroundColor = ConsoleColor.Cyan;
                            Console.WriteLine("Wypijasz miksturę szybkości! Twoja szansa na unik wzrosła do 75% na czas tej walki!");
                            Console.ResetColor();
                        }
                        else
                        {
                            Console.WriteLine("Brak mikstur szybkości!");
                        }
                    }
                    else if (wybor == "7")
                    {
                        PokazStatystyki(gracz);
                    }
                    else if (wybor == "8")
                    {
                        gracz.CalkowityAtak = atakPrzedWalka;
                        gracz.defensywa = defensywaPrzedWalka;
                        ZapisGry.Zapisz(gracz);
                        Console.WriteLine("\nKoniec gry, Dziękujemy za granie!");
                        Environment.Exit(0);
                    }
                    else
                    {
                        Console.WriteLine("To nie jest możliwe.");
                    }
                }

                gracz.CalkowityAtak = atakPrzedWalka;
                gracz.defensywa = defensywaPrzedWalka;

                if (!gracz.CzyZyje())
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nUmarłeś...");
                    Console.ResetColor();
                    Console.WriteLine("Może następnym razem się uda.");
                    return;
                }
                else if (!Rycerz.CzyZyje())
                {
                    Console.WriteLine("\n========================================");
                    gracz.xp += Rycerz.NagrodaXP;
                    gracz.zloto += Rycerz.NagrodaZloto;
                    gracz.ZabiteDowolneRycerze++;
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine($"Pokonałeś Rycerza! Zdobywasz {Rycerz.NagrodaXP} XP oraz {Rycerz.NagrodaZloto} złota.");
                    Console.ResetColor();

                    if (Rycerz.Nazwa == "Upadły rycerz") gracz.ZabiciUpadliRycerze++;
                    else if (Rycerz.Nazwa == "Rycerz Przysięgi") gracz.ZabiciRycerzePrzysiegi++;
                    else if (Rycerz.Nazwa == "Paladyn") gracz.ZabiciPaladyni++;

                    if (gracz.AktywnyQuestWiedzmy == 1)
                        Console.WriteLine($"Postęp zadania (1/4): {gracz.ZabiciUpadliRycerze}/5 Upadłych rycerzy.");
                    else if (gracz.AktywnyQuestWiedzmy == 2)
                        Console.WriteLine($"Postęp zadania (2/4): {gracz.ZabiciRycerzePrzysiegi}/5 Rycerzy Przysięgi");
                    else if (gracz.AktywnyQuestWiedzmy == 3)
                        Console.WriteLine($"Postęp zadania (3/4): Upadły ({gracz.ZabiciUpadliRycerze}/1) | Przysięgi ({gracz.ZabiciRycerzePrzysiegi}/1) | Paladyn ({gracz.ZabiciPaladyni}/1)");
                    else if (gracz.AktywnyQuestWiedzmy == 4)
                        Console.WriteLine($"Postęp zadania (4/4): {gracz.ZabiteDowolneRycerze}/20 dowolnych rycerzy.");

                    SprawdzAwans(gracz);
                    ZapisGry.Zapisz(gracz);
                    Console.WriteLine("========================================");
                }

                Console.WriteLine("\nCzy chcesz dalej walczyć?\t1. Tak | 2. Wróć do HUBu");
                string wybor2 = Console.ReadLine();

                if (wybor2 == "2")
                {
                    Console.WriteLine("Opuszczasz teren opanowany przez martwych rycerzy i wracasz do HUBu.");
                    chec = false;
                }
            }
        }

        // =====================================================================
        //                        BOSS - DOWÓDCA RYCERZY
        // =====================================================================
        static void DowodcaRycerzy(bohater gracz)
        {
            Przeciwnik boss = new Przeciwnik
            {
                Nazwa = "DOWODCA",
                Level = 40,
                HP = 5000,
                Atak = 100,
                NagrodaXP = 500,
                NagrodaZloto = 250,
                Kolor = "czerwony"
            };

            Console.WriteLine("\n========================================");
            Kolory($"I nagle ziemia zaczyna wchłaniać rycerzy i wyłania się : {boss.Nazwa} (LVL: {boss.Level}, HP: {boss.HP})", boss.Kolor);
            Console.WriteLine("========================================");

            int atakPrzedWalka = gracz.CalkowityAtak;
            int defensywaPrzedWalka = gracz.defensywa;
            bool pierwszyAtak = true;
            bool aktywnaSzybkosc = false;

            if (gracz.level < 70)
            {
                Console.WriteLine("Przestraszyłeś się BOSS'a przez co bijesz o 25% słabiej");
                gracz.CalkowityAtak = (int)(atakPrzedWalka * 0.75);
            }

            while (gracz.CzyZyje() && boss.CzyZyje())
            {
                int wyswietlaneHPBossa = Math.Max(0, boss.HP);
                Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Atak: {gracz.CalkowityAtak} | Def: {gracz.defensywa}");
                Console.WriteLine($"{boss.Nazwa} HP: {wyswietlaneHPBossa}");
                Console.WriteLine("Wybierz akcję:");
                Console.WriteLine("1. Atakuj mieczem");
                Console.WriteLine("2. Uciekaj do HUBu");
                Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                Console.WriteLine($"5. Wypij miksturę defensywy [Posiadasz: {gracz.mikstury.Defensywa}]");
                Console.WriteLine($"6. Wypij miksturę szybkości [Posiadasz: {gracz.mikstury.Szybkosc}]");
                Console.WriteLine("7. Statystyki");

                string wybor = Console.ReadLine();
                if (wybor == "1")
                {
                    if (gracz.level < 80 && pierwszyAtak)
                    {
                        Console.WriteLine("Pudłujesz całkowicie pierwsze uderzenie");
                        pierwszyAtak = false;
                    }
                    else
                    {
                        int zadaneObrazenia = ObliczAtakGracza(gracz, out bool czyKrytyk);
                        boss.HP -= zadaneObrazenia;
                        wyswietlaneHPBossa = Math.Max(0, boss.HP);

                        if (czyKrytyk)
                        {
                            Console.ForegroundColor = ConsoleColor.Yellow;
                            Console.Write("KRYTYK! (1.5x) ");
                            Console.ResetColor();
                        }
                        Console.WriteLine($"Uderzasz BOSS'a {boss.Nazwa} za {zadaneObrazenia} obr! Zostało mu {wyswietlaneHPBossa} HP");
                    }

                    if (boss.CzyZyje())
                    {
                        int szansaNaUnik = aktywnaSzybkosc ? 65 : 33;
                        if (losuj.Next(1, 101) > szansaNaUnik)
                        {
                            int otrzymaneObrazenia = ObliczObrazenia(boss.Atak, gracz.defensywa);
                            int zablokowane = boss.Atak - otrzymaneObrazenia;

                            gracz.HP -= otrzymaneObrazenia;
                            int wyswietlaneHPGracza = Math.Max(0, gracz.HP);

                            if (zablokowane > 0)
                                Console.WriteLine($"{boss.Nazwa} kontratakuje za {otrzymaneObrazenia} obr. (zablokowano {zablokowane} obr.)! Twoje HP: {wyswietlaneHPGracza}");
                            else
                                Console.WriteLine($"{boss.Nazwa} kontratakuje za {otrzymaneObrazenia} obr.! Twoje HP: {wyswietlaneHPGracza}");
                        }
                        else
                        {
                            Console.WriteLine("Uniknąłeś ciosu BOSS'a!");
                        }
                    }
                }
                else if (wybor == "2")
                {
                    Console.WriteLine("Obsrałeś Gacie uciekasz do HUBa");
                    gracz.CalkowityAtak = atakPrzedWalka;
                    gracz.defensywa = defensywaPrzedWalka;
                    return;
                }
                else if (wybor == "3")
                {
                    if (gracz.mikstury.Sila > 0)
                    {
                        gracz.mikstury.Sila--;
                        gracz.CalkowityAtak += (int)(gracz.CalkowityAtak * 0.25);
                        Console.WriteLine($"Czujesz się jakby silniej. Twój atak wzrósł do {gracz.CalkowityAtak}!");
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur siły!");
                    }
                }
                else if (wybor == "4")
                {
                    if (gracz.mikstury.Leczenie > 0)
                    {
                        gracz.mikstury.Leczenie--;
                        gracz.HP = Math.Min(gracz.BazoweMaxHP, gracz.HP + 30);

                        Console.Write("Pijesz potkę, która daje ci ");
                        Console.ForegroundColor = ConsoleColor.Green;
                        Console.Write("+30 HP! ");
                        Console.ResetColor();
                        Console.WriteLine($"Twoje HP: {gracz.HP}/{gracz.BazoweMaxHP}");
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur leczenia!");
                    }
                }
                else if (wybor == "5")
                {
                    if (gracz.mikstury.Defensywa > 0)
                    {
                        gracz.mikstury.Defensywa--;
                        int bonusDef = Math.Max(200, (int)(gracz.defensywa * 0.25));
                        gracz.defensywa += bonusDef;
                        double aktualnaRedukcja = PobierzRedukcjeObrony(gracz.defensywa) * 100.0;

                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.WriteLine($"Wypijasz miksturę defensywy! Twoja obrona wzrosła o +{bonusDef} do {gracz.defensywa} (Redukcja: {aktualnaRedukcja:F1}%)!");
                        Console.ResetColor();
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur defensywy!");
                    }
                }
                else if (wybor == "6")
                {
                    if (gracz.mikstury.Szybkosc > 0)
                    {
                        gracz.mikstury.Szybkosc--;
                        aktywnaSzybkosc = true;
                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.WriteLine("Wypijasz miksturę szybkości! Twoja szansa na unik wzrosła do 65% na czas tej walki!");
                        Console.ResetColor();
                    }
                    else
                    {
                        Console.WriteLine("Brak mikstur szybkości!");
                    }
                }
                else if (wybor == "7")
                {
                    PokazStatystyki(gracz);
                }
                else
                {
                    Console.WriteLine("To nie jest możliwe.");
                }
            }

            gracz.CalkowityAtak = atakPrzedWalka;
            gracz.defensywa = defensywaPrzedWalka;

            if (!gracz.CzyZyje())
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"\nUmarłeś w walce z {boss.Nazwa}...");
                Console.ResetColor();
            }
            else if (!boss.CzyZyje())
            {
                Console.WriteLine("\n========================================");
                gracz.xp += boss.NagrodaXP;
                gracz.zloto += boss.NagrodaZloto;
                gracz.PokonanyDowodcaRycerzy = true;
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine($"Pokonałeś BOSS'a {boss.Nazwa}! Zdobywasz {boss.NagrodaXP} XP oraz {boss.NagrodaZloto} złota.");
                Console.ResetColor();
                SprawdzAwans(gracz);
                ZapisGry.Zapisz(gracz);
                Console.WriteLine("========================================");
            }
        }

        static void PiszPowoli(string tekst)
        {
            foreach (char znak in tekst)
            {
                Console.Write(znak);
                Thread.Sleep(30);
            }
            Console.WriteLine();
        }

        // =====================================================================
        //                          QUESTLINE GREGA
        // =====================================================================
        static void rozmawiajZGriegiem(bohater gracz)
        {

            if (gracz.ZakonczonyQuestlineGrega)
            {
                PiszPowoli("Greg: Nie mam już dla ciebie więcej zadań, bohaterze! Szerokiej drogi na innych wyspach.");
                return;
            }

            if (gracz.AktywnyQuestGrega == 0)
            {
                PiszPowoli($"Greg: Witaj, {gracz.nick}! Zapoluj na ghoule w okolicy, a na pewno ci się to opłaci.");
                PiszPowoli("Greg: Twoim pierwszym zadaniem będzie zabicie 3 słabych ghouli.");
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine("Nagroda: 20 złota i 25 XP");
                Console.ResetColor();
                gracz.AktywnyQuestGrega = 1;
                ResetujLiczniki(gracz);
                ZapisGry.Zapisz(gracz);
            }
            else if (gracz.AktywnyQuestGrega == 1)
            {
                if (gracz.ZabiteSlabeGhoule >= 3)
                {
                    PiszPowoli($"Greg: Świetna robota, {gracz.nick}! Poradziłeś sobie z tymi bestiami.");
                    ZakonczQuestGrega(gracz, 20, 25, 2);

                    PiszPowoli($"Greg: Mam dla ciebie kolejne zadanie {gracz.nick}. Zabij po 1 ghoulu każdego typu.");
                    Console.WriteLine("Nagroda: 50 złota i 30 XP");
                }
                else
                {
                    PiszPowoli($"Greg: Wróć, gdy zabijesz 3 słabe ghoule ({gracz.ZabiteSlabeGhoule}/3).");
                }
            }
            else if (gracz.AktywnyQuestGrega == 2)
            {
                if (gracz.ZabiteSlabeGhoule >= 1 && gracz.ZabiteGhoule >= 1 && gracz.ZabiteSilneGhoule >= 1)
                {
                    PiszPowoli("Greg: Gratulacje za wykonanie 2 mojego zadania! Jeszcze tylko 3 i jesteś wolny, za ukończenie wszystkich dostaniesz dostęp do mapy.");
                    ZakonczQuestGrega(gracz, 50, 30, 3);

                    PiszPowoli("Greg: Zabij 3 silnych ghouli, 2 zwykłych i 1 słabego ghoula.");
                    Console.WriteLine("Nagroda: 75 złota i 40 XP");
                }
                else
                {
                    PiszPowoli($"Greg: Brakuje ci jeszcze celów (Słabe: {gracz.ZabiteSlabeGhoule}/1, Zwykłe: {gracz.ZabiteGhoule}/1, Silne: {gracz.ZabiteSilneGhoule}/1).");
                }
            }
            else if (gracz.AktywnyQuestGrega == 3)
            {
                if (gracz.ZabiteSlabeGhoule >= 1 && gracz.ZabiteGhoule >= 2 && gracz.ZabiteSilneGhoule >= 3)
                {
                    PiszPowoli("Greg: Wykonałeś już 3 zadania ode mnie, jesteś coraz bliżej końca! Czy wiedziałeś, że magowie zadają 2x mniej obrażeń ghoulom?");
                    ZakonczQuestGrega(gracz, 75, 40, 4);

                    PiszPowoli("Greg: Zabij 5 silnych ghouli i 5 zwykłych ghouli.");
                    Console.WriteLine("Nagroda: 100 złota i 50 XP");
                }
                else
                {
                    PiszPowoli($"Greg: Jeszcze nie skończyłeś (Słabe: {gracz.ZabiteSlabeGhoule}/1, Zwykłe: {gracz.ZabiteGhoule}/2, Silne: {gracz.ZabiteSilneGhoule}/3).");
                }
            }
            else if (gracz.AktywnyQuestGrega == 4)
            {
                if (gracz.ZabiteGhoule >= 5 && gracz.ZabiteSilneGhoule >= 5)
                {
                    PiszPowoli("Greg: Już powoli zbliżamy się ku końcowi. Co zamierzasz zrobić po ukończeniu moich zadań? Udać się na inne wyspy czy dokończyć tę?");
                    ZakonczQuestGrega(gracz, 100, 50, 5);

                    PiszPowoli("Greg: Ostatnie zadanie: zabij 10 silnych ghouli, 10 zwykłych ghouli i 10 słabych ghouli.");
                    Console.WriteLine("Nagroda: 3 potki każdego rodzaju oraz Mapa");
                }
                else
                {
                    PiszPowoli($"Greg: Brakuje ci jeszcze ghouli (Zwykłe: {gracz.ZabiteGhoule}/5, Silne: {gracz.ZabiteSilneGhoule}/5).");
                }
            }
            else if (gracz.AktywnyQuestGrega == 5)
            {
                if (gracz.ZabiteSlabeGhoule >= 10 && gracz.ZabiteGhoule >= 10 && gracz.ZabiteSilneGhoule >= 10)
                {
                    PiszPowoli($"Greg: Niesamowite, {gracz.nick}! Ukończyłeś wszystkie moje zadania. Oto twoja nagroda i mapa świata!");
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine("Otrzymujesz: +3 mikstury każdego rodzaju oraz dostęp do mapy!");
                    Console.ResetColor();
                    gracz.mikstury.Sila += 3;
                    gracz.mikstury.Szybkosc += 3;
                    gracz.mikstury.Defensywa += 3;
                    gracz.mikstury.Leczenie += 3;
                    gracz.AktywnyQuestGrega = 6;


                    gracz.ZakonczonyQuestlineGrega = true;

                    ResetujLiczniki(gracz);
                    ZapisGry.Zapisz(gracz);
                }
                else
                {
                    PiszPowoli($"Greg: To ostatnie zadanie! (Słabe: {gracz.ZabiteSlabeGhoule}/10, Zwykłe: {gracz.ZabiteGhoule}/10, Silne: {gracz.ZabiteSilneGhoule}/10).");
                }
            }
        }

        static void ZakonczQuestGrega(bohater gracz, int zloto, int xp, int kolejnyQuest)
        {
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"Otrzymujesz nagrodę: +{zloto} złota oraz +{xp} XP!");
            Console.ResetColor();

            gracz.zloto += zloto;
            gracz.xp += xp;
            gracz.AktywnyQuestGrega = kolejnyQuest;
            ResetujLiczniki(gracz);
            SprawdzAwans(gracz);
            ZapisGry.Zapisz(gracz);
        }


        // =====================================================================
        //                         QUESTLINE WIEDŹMY
        // =====================================================================
        static void Wiedzma(bohater gracz)
        {
            if (gracz.level < 15)
            {
                Console.ForegroundColor = ConsoleColor.Red;
                PiszPowoli("Nie jesteś wart mego czasu wynocha albo cię zamienię w ghoula.");
                Console.ResetColor();
                return;
            }


            if (gracz.ZakonczonyQuestlineWiedzmy)
            {
                PiszPowoli("Wiedźma: Ukończyłeś wszystkie moje zadania, może na kolejnych wyspach się pojawię i dam ci nowe.");
                return;
            }

            switch (gracz.AktywnyQuestWiedzmy)
            {
                case 0:
                    PiszPowoli("Witaj śmiertelniku, mam dla ciebie opłacalne zadanie. Czy chcesz się go podjąć? | 1. Tak \t2. Nie");
                    string wybor = Console.ReadLine();

                    if (wybor == "1")
                    {
                        PiszPowoli("Wiedźma: Dobrze, twoim zadaniem będzie zabicie 5 Upadłych Rycerzy.");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 50 złota i 50 XP");
                        Console.ResetColor();

                        gracz.AktywnyQuestWiedzmy = 1;
                        ResetujLicznikiRycerzy(gracz);
                        ZapisGry.Zapisz(gracz);
                    }
                    else if (wybor == "2")
                    {
                        PiszPowoli("Wiedźma: Nie to nie, twoja strata.");
                    }
                    else
                    {
                        Console.WriteLine("Zły wybór.");
                    }
                    break;

                case 1:
                    if (gracz.ZabiciUpadliRycerze >= 5)
                    {
                        PiszPowoli($"Wiedźma: Nieźle jak na takiego plebsa, {gracz.nick}.");
                        ZakonczQuestWiedzmy(gracz, 50, 50, 2);

                        PiszPowoli("Wiedźma: Kolejnym twoim zadaniem będzie zabicie 5 Rycerzy Przysięgi.");
                        Console.WriteLine("Nagroda: 75 złota i 60 XP");
                    }
                    else
                    {
                        PiszPowoli($"Wiedźma: Wróć, gdy zabijesz 5 Upadłych Rycerzy ({gracz.ZabiciUpadliRycerze}/5).");
                    }
                    break;

                case 2:
                    if (gracz.ZabiciRycerzePrzysiegi >= 5)
                    {
                        PiszPowoli($"Wiedźma: Całkiem nieźle, {gracz.nick}. Spełniłeś moje oczekiwania.");
                        ZakonczQuestWiedzmy(gracz, 75, 60, 3);

                        PiszPowoli("Wiedźma: Twoim następnym zadaniem będzie zabicie po 1 Rycerzu każdego typu.");
                        Console.WriteLine("Nagroda: 100 złota i 75 XP");
                    }
                    else
                    {
                        PiszPowoli($"Wiedźma: Wróć, gdy zabijesz 5 Rycerzy Przysięgi ({gracz.ZabiciRycerzePrzysiegi}/5).");
                    }
                    break;

                case 3:
                    if (gracz.ZabiciUpadliRycerze >= 1 &&
                        gracz.ZabiciRycerzePrzysiegi >= 1 &&
                        gracz.ZabiciPaladyni >= 1)
                    {
                        PiszPowoli($"Wiedźma: Dobrze się spisałeś, {gracz.nick}.");
                        ZakonczQuestWiedzmy(gracz, 100, 75, 4);

                        PiszPowoli("Wiedźma: Twoim następnym zadaniem będzie zabicie 20 dowolnych rycerzy.");
                        Console.WriteLine("Nagroda: 150 złota i 100 XP");
                    }
                    else
                    {
                        PiszPowoli($"Wiedźma: Wróć, gdy zabijesz po 1 Rycerzu każdego typu: Upadły ({gracz.ZabiciUpadliRycerze}/1), Przysięgi ({gracz.ZabiciRycerzePrzysiegi}/1), Paladyn ({gracz.ZabiciPaladyni}/1).");
                    }
                    break;

                case 4:
                    if (gracz.ZabiteDowolneRycerze >= 20)
                    {
                        PiszPowoli($"Wiedźma: Niesamowite, {gracz.nick}! Pokazałeś, że jesteś godnym wojownikiem.");
                        ZakonczQuestWiedzmy(gracz, 150, 100, 5);

                        PiszPowoli("Wiedźma: Twoim następnym zadaniem bojowym będzie zabicie 5 Paladynów oraz 5 Rycerzy Przysięgi.");
                        Console.WriteLine("Nagroda: 200 złota i 150 XP");
                    }
                    else
                    {
                        PiszPowoli($"Wiedźma: Zabij jeszcze {20 - gracz.ZabiteDowolneRycerze} rycerzy ({gracz.ZabiteDowolneRycerze}/20).");
                    }
                    break;

                case 5:
                    if (gracz.ZabiciPaladyni >= 5 && gracz.ZabiciRycerzePrzysiegi >= 5)
                    {
                        PiszPowoli($"Wiedźma: Niesamowite, {gracz.nick}! Pokazałeś, że jesteś godnym wojownikiem.");
                        ZakonczQuestWiedzmy(gracz, 200, 150, 6);

                        PiszPowoli("Wiedźma: Zabij 30 Upadłych Rycerzy.");
                        Console.WriteLine("Nagroda: 150 złota i 100 XP");
                    }
                    else
                    {
                        PiszPowoli($"Wiedźma: Brakuje ci jeszcze: Paladynów ({gracz.ZabiciPaladyni}/5) oraz Rycerzy Przysięgi ({gracz.ZabiciRycerzePrzysiegi}/5).");
                    }
                    break;

                case 6:
                    if (gracz.ZabiciUpadliRycerze >= 30)
                    {
                        PiszPowoli($"Wiedźma: Brawo, jeszcze tylko dwa zadania, {gracz.nick}, i koniec.");
                        ZakonczQuestWiedzmy(gracz, 150, 100, 7);

                        PiszPowoli("Wiedźma: Zabij 10 Paladynów, 20 Rycerzy Przysięgi i 30 Upadłych Rycerzy.");
                        Console.WriteLine("Nagroda: 300 złota i 200 XP");
                    }
                    else
                    {
                        PiszPowoli($"Wiedźma: Zabij jeszcze {30 - gracz.ZabiciUpadliRycerze} Upadłych Rycerzy ({gracz.ZabiciUpadliRycerze}/30).");
                    }
                    break;

                case 7:
                    if (gracz.ZabiciPaladyni >= 10 &&
                        gracz.ZabiciRycerzePrzysiegi >= 20 &&
                        gracz.ZabiciUpadliRycerze >= 30)
                    {
                        PiszPowoli($"Wiedźma: Niesamowite, {gracz.nick}! Pokazałeś, że jesteś godnym wojownikiem.");
                        ZakonczQuestWiedzmy(gracz, 300, 200, 8);

                        PiszPowoli("Wiedźma: Zabij Dowódcę Rycerzy (BOSS).");
                        Console.WriteLine("Nagroda: 500 złota i 300 XP");
                    }
                    else
                    {
                        PiszPowoli($"Wiedźma: Brakuje ci jeszcze: Paladynów ({gracz.ZabiciPaladyni}/10), Rycerzy Przysięgi ({gracz.ZabiciRycerzePrzysiegi}/20), Upadłych Rycerzy ({gracz.ZabiciUpadliRycerze}/30).");
                    }
                    break;

                case 8:
                    if (gracz.PokonanyDowodcaRycerzy)
                    {
                        PiszPowoli($"Wiedźma: {gracz.nick}, pokazałeś, że jesteś godny przejścia do następnego piętra lochów.");


                        gracz.ZakonczonyQuestlineWiedzmy = true;

                        ZakonczQuestWiedzmy(gracz, 500, 300, 9);

                        PiszPowoli("Wiedźma: To koniec, nie mam więcej zadań dla ciebie.");
                    }
                    else
                    {
                        PiszPowoli("Wiedźma: Pokonaj BOSS'a i wtedy wróć do mnie.");
                    }
                    break;

                default:
                    PiszPowoli("Wiedźma: Ukończyłeś wszystkie moje zadania, może na kolejnych wyspach się pojawię i dam ci nowe.");
                    break;
            }
        }


        static void ZakonczQuestWiedzmy(bohater gracz, int zloto, int xp, int kolejnyQuest)
        {
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"Otrzymujesz nagrodę: +{zloto} złota oraz +{xp} XP!");
            Console.ResetColor();

            gracz.zloto += zloto;
            gracz.xp += xp;
            gracz.AktywnyQuestWiedzmy = kolejnyQuest;
            ResetujLicznikiRycerzy(gracz);
            SprawdzAwans(gracz);
            ZapisGry.Zapisz(gracz);
        }

        // =====================================================================
        //                       QUESTLINE DZORDZO
        // =====================================================================

        static void DzordzoAutomaty(bohater gracz)
        {
            if (gracz.level < 50)
            {
                PiszPowoli("Mordeczko dzis nie jest wtorek dzis nie ma automatów");
                return;
            }

            if (gracz.ZakonczonyQuestlineDzordzo)
            {
                PiszPowoli("DZORDZO777 : Ukończyłeś wtorkowe automaty może w następnym kasynie się pojawimy i pokrecimy");
                return;
            }

            switch (gracz.AktywnyQuestDzordzo)
            {
                case 0:
                    PiszPowoli("DZORDZO777 : Witaj Automatowiczu tutaj dzordzo czy chcesz pokręcić ze mna wtorkowe automaty? | 1. Tak \t2. Nie");
                    string wybor = Console.ReadLine()?.Trim();

                    if (wybor == "1")
                    {
                        PiszPowoli("DZORDZO777 : Zajebiście lecimy na automaty. O kurwa widzisz te zombiaki? Zabiłbyś je byśmy mogli pokręcić.");
                        PiszPowoli("Zadanie : Zabij 5 Rezonatorów");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 200 złota i 100 XP");
                        Console.ResetColor();

                        gracz.AktywnyQuestDzordzo = 1;
                        ResetujLicznikiZombie(gracz);
                        ZapisGry.Zapisz(gracz);
                    }
                    else if (wybor == "2")
                    {
                        PiszPowoli("DZORDZO777 : Czemu tak chciałem byśmy razem pokręcili na automatach.");
                    }
                    else
                    {
                        Console.WriteLine("Zły wybór.");
                    }
                    break;

                case 1:
                    if (gracz.ZabiciRezonatorzy >= 5)
                    {
                        PiszPowoli("DZORDZO777 : Zajebiście przez ciebie będzie MEGA BIG WIN.");
                        ZakonczQuestDzordzo(gracz, 200, 100, 2);

                        PiszPowoli("DZORDZO777 : No kurwa tu jest jakiś spawner ja postoje tam w rogu i dopóki ich nie zabijesz poczekam wierze w ciebie.");
                        PiszPowoli("Zadanie : Zabij 5 zroślaków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 250 złota i 150 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć ({gracz.ZabiciRezonatorzy}/5).");
                    }
                    break;
                case 2:
                    if (gracz.ZabiciZroslacy >= 5)
                    {
                        PiszPowoli("DZORDZO777 : MEGA BIG WIN! Dobra robota, maszyna sypie aż miło!");
                        ZakonczQuestDzordzo(gracz, 250, 150, 3);

                        PiszPowoli("DZORDZO777 : Słuchaj, żeby dojść do sali VIP i zgarnąć główną pulę, musimy wyczyścić cały ten lokal. Zobacz, po automatach skaczą jakieś pokraki!");
                        PiszPowoli("Zadanie : Zabij 5 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 300 złota i 200 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć ({gracz.ZabiciZroslacy}/5).");
                    }
                    break;

                case 3:
                    if (gracz.ZabiciSkoczcy >= 5)
                    {
                        PiszPowoli("DZORDZO777 : Pięknie, przestały wreszcie skakać po przyciskach! Lecimy dalej z tematem!");
                        ZakonczQuestDzordzo(gracz, 300, 200, 4);

                        PiszPowoli("DZORDZO777 : Nastepne zadanie to : ...");
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć ({gracz.ZabiciSkoczcy}/5).");
                    }
                    break;
            }
        }




                    static void ZakonczQuestDzordzo(bohater gracz, int zloto, int xp, int kolejnyQuest)
        {
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"Otrzymujesz nagrodę: +{zloto} złota oraz +{xp} XP!");
            Console.ResetColor();

            gracz.zloto += zloto;
            gracz.xp += xp;
            gracz.AktywnyQuestDzordzo = kolejnyQuest;
            ResetujLicznikiZombie(gracz);
            SprawdzAwans(gracz);
            ZapisGry.Zapisz(gracz);
        }




        // =====================================================================
        //                       FUNKCJA ZMIANY KOLORÓW
        // =====================================================================
        static void Kolory(string tekst, string kolor = "bialy")
            {
                if (kolor == "czerwony") Console.ForegroundColor = ConsoleColor.Red;
                else if (kolor == "zielony") Console.ForegroundColor = ConsoleColor.Green;
                else if (kolor == "bialy") Console.ForegroundColor = ConsoleColor.White;
                else if (kolor == "szary") Console.ForegroundColor = ConsoleColor.Gray;
                else Console.ResetColor();

                Console.WriteLine(tekst);
                Console.ResetColor();
            }

            // =====================================================================
            //                            GŁÓWNA FUNKCJA
            // =====================================================================
            static void Main(string[] args)
            {
                bohater gracz = null;

                try
                {
                    gracz = ZapisGry.Wczytaj();
                }
                catch (InvalidDataException ex)
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine($"Błąd wczytywania zapisu: {ex.Message}");
                    Console.WriteLine("Tworzenie nowej postaci...");
                    Console.ResetColor();
                }

                if (gracz == null)
                {
                    Console.Write("Podaj swój nick: ");
                    string wpisanynick = Console.ReadLine();
                    string wybranaKlasa = "";
                    string wybranaWyspa = "";
                    int startoweHP = 100;
                    int startowyAtak = 10;
                    int startowaMana = 50;

                    bool petla = true;
                    while (petla)
                    {
                        Console.WriteLine("\nWybierz klasę postaci:");
                        Console.WriteLine("1. Wojownik (HP: 130, Atak: 12, Mana: 20)");
                        Console.WriteLine("2. Mag (HP: 80, Atak: 16, Mana: 100)");
                        Console.Write("Twój wybór (1 lub 2): ");
                        string wybor = Console.ReadLine();

                        if (wybor == "1")
                        {
                            wybranaKlasa = "Wojownik";
                            startoweHP = 130;
                            startowyAtak = 12;
                            startowaMana = 20;
                            petla = false;
                        }
                        else if (wybor == "2")
                        {
                            wybranaKlasa = "Mag";
                            startoweHP = 80;
                            startowyAtak = 16;
                            startowaMana = 100;
                            petla = false;
                        }
                        else
                        {
                            Console.WriteLine("Nieprawidłowy wybór! Wpisz 1 lub 2.");
                        }
                    }

                    petla = true;
                    while (petla)
                    {
                        Console.WriteLine("\n1. Zatoka Wisielców (Zalecana dla klasy Wojownik)");
                        Console.WriteLine("2. Szklany Atol (Zalecany dla klasy Mag)");
                        Console.WriteLine("3. Wyspy Szmaragdowej Mgły (Neutralna wyspa dobra dla dwóch klas)");
                        Console.Write("Wybierz sobie startową wyspę: ");
                        string wybor = Console.ReadLine();

                        if (wybor == "1")
                        {
                            wybranaWyspa = "Zatoka Wisielców";
                            Console.WriteLine($"Wybrałeś {wybranaWyspa}");
                            petla = false;
                        }
                        else if (wybor == "2")
                        {
                            wybranaWyspa = "Szklany Atol";
                            Console.WriteLine($"Wybrałeś {wybranaWyspa}");
                            petla = false;
                        }
                        else if (wybor == "3")
                        {
                            wybranaWyspa = "Wyspy Szmaragdowej Mgły";
                            Console.WriteLine($"Wybrałeś {wybranaWyspa}");
                            petla = false;
                        }
                        else
                        {
                            Console.WriteLine("Zły wybór spróbuj ponownie");
                        }
                    }

                    gracz = new bohater();
                    gracz.nick = wpisanynick;
                    gracz.klasa = wybranaKlasa;
                    gracz.wyspa = wybranaWyspa;
                    gracz.mikstury = new Mikstury();
                    gracz.mikstury.Sila = 0;
                    gracz.mikstury.Szybkosc = 0;
                    gracz.mikstury.Defensywa = 0;
                    gracz.mikstury.Leczenie = 1;
                    gracz.mana = startowaMana;
                    gracz.level = 1;
                    gracz.xp = 0;
                    gracz.zloto = 25;
                    gracz.BazoweMaxHP = startoweHP;
                    gracz.HP = startoweHP;
                    gracz.BazowyAtak = startowyAtak;
                    gracz.CalkowityAtak = startowyAtak;
                    gracz.Samouczek = false;

                    Console.WriteLine($"\nUtworzono postać: {gracz.nick} ({gracz.klasa})! Twoja lokalizacja: {gracz.wyspa}.");
                    ZapisGry.Zapisz(gracz);
                }

                Console.WriteLine($"Witamy ponownie, {gracz.nick} ({gracz.klasa})!\tzrespiłeś się w: {gracz.wyspa}.");

                if (!gracz.Samouczek)
                {
                    Console.WriteLine("\nCzy chciałbyś przejść samouczek --- 1. Tak\t2. Nie");
                    Console.Write("Twój wybór: ");
                    string wybor = Console.ReadLine();
                    gracz.Samouczek = true;

                    if (wybor == "1")
                    {
                        Console.Clear();
                        PiszPowoli("Świetny wybór! Zanim ruszysz na pole bitwy, pokażę Ci, jak przetrwać w tym świecie.");
                        Thread.Sleep(1000);

                        Przedmiot mieczStartowy = new Przedmiot
                        {
                            Slot = "Bron",
                            Nazwa = "Drewniany miecz",
                            Cena = 10,
                            Atk = 10,
                            Def = 0,
                            HP = 0,
                            Mana = 0,
                            Kryt = 5
                        };
                        UstawZalozony(gracz, mieczStartowy);
                        gracz.BazowyAtak += mieczStartowy.Atk;
                        gracz.CalkowityAtak += mieczStartowy.Atk;

                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("\n[OTRZYMANO PRZEDMIOT]: Drewniany miecz (+10 Ataku, +5% Kryt) - założony automatycznie!");
                        Console.ResetColor();
                        Thread.Sleep(1000);

                        Console.WriteLine("\n--- WSKAZÓWKA DLA TWOJEJ KLASY ---");
                        if (gracz.klasa == "Mag")
                        {
                            Console.WriteLine("Wybrałeś Maga: masz potężny atak i dużo many, ale tylko 80 HP.");
                            Console.WriteLine("Pamiętaj, że magowie zadają 2x mniej obrażeń ghoulom — kup zapas mikstur leczenia!");
                        }
                        else
                        {
                            Console.WriteLine("Wybrałeś Wojownika: masz 130 HP, co pozwoli Ci łatwo przetrwać pierwsze starcia.");
                        }
                        Console.WriteLine("\nNaciśnij dowolny klawisz, aby przejść do treningu walki...");
                        Console.ReadKey();

                        Console.Clear();
                        Console.WriteLine("=== TRENING WALKI ===");
                        Console.WriteLine("Przed Tobą stoi Manekin Treningowy (HP: 25). Pokonaj go!");
                        int hpManekina = 25;

                        while (hpManekina > 0)
                        {
                            Console.WriteLine($"\nTwoje HP: {gracz.HP}/{gracz.BazoweMaxHP} | Twój Atak: {gracz.CalkowityAtak}");
                            Console.WriteLine($"Manekin HP: {hpManekina}");
                            Console.WriteLine("1. Atakuj mieczem");
                            Console.WriteLine($"2. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                            Console.Write("Akcja: ");
                            string akcja = Console.ReadLine();

                            if (akcja == "1")
                            {
                                int zadane = ObliczAtakGracza(gracz, out bool czyKrytyk);
                                hpManekina -= zadane;

                                if (czyKrytyk)
                                {
                                    Console.ForegroundColor = ConsoleColor.Yellow;
                                    Console.Write("KRYTYK! (1.5x) ");
                                    Console.ResetColor();
                                }
                                Console.WriteLine($"Uderzasz manekina za {zadane} obrażeń!");
                                if (hpManekina > 0)
                                {
                                    Console.WriteLine("Manekin oddaje (ćwiczebnie) za 2 obr. (W prawdziwej walce masz 50% szans na unik!).");
                                    gracz.HP = Math.Max(1, gracz.HP - 2);
                                }
                            }
                            else if (akcja == "2")
                            {
                                if (gracz.mikstury.Leczenie > 0)
                                {
                                    gracz.mikstury.Leczenie--;
                                    gracz.HP = Math.Min(gracz.BazoweMaxHP, gracz.HP + 30);
                                    Console.ForegroundColor = ConsoleColor.Green;
                                    Console.WriteLine("Wypito miksturę! Odzyskano HP.");
                                    Console.ResetColor();
                                }
                                else
                                {
                                    Console.ForegroundColor = ConsoleColor.Red;
                                    Console.WriteLine("UWAŻAJ: W prawdziwej walce próba wypicia pustej mikstury kosztuje Cię 5 HP!");
                                    Console.ResetColor();
                                }
                            }
                            else
                            {
                                Console.WriteLine("Wpisz 1 lub 2.");
                            }
                        }

                        gracz.HP = gracz.BazoweMaxHP;
                        Console.ForegroundColor = ConsoleColor.Green;
                        Console.WriteLine("\nŚwietnie! Manekin pokonany, a Twoje HP zostało odnowione do pełna.");
                        Console.ResetColor();
                        Thread.Sleep(1000);

                        Console.WriteLine("\n=== ZASADY PRZETRWANIA (WAŻNE!) ===");
                        Console.WriteLine("1. BLOKADA LOCHÓW: Gdy wejdziesz polować na ghoule, nie wrócisz do HUBu, dopóki nie wbijesz 5 POZIOMU!");
                        Console.WriteLine("2. PRZYGOTOWANIE: Zanim tam pójdziesz, zajrzyj w HUBie do 'Dzielnicy sklepowej' (opcja 5) po mikstury leczenia (10g/szt.) lub sprzęt u Kowala.");
                        Console.WriteLine("3. CELE GRY: Od 10 LVL możesz wyzwać BOSSa (BERU), a od 15 LVL odblokujesz Wiedźmę i Martwych Rycerzy.");
                        Console.WriteLine("\nNaciśnij dowolny klawisz, aby podejść do Grega po pierwsze zadanie...");
                        Console.ReadKey();

                        Console.Clear();
                        Console.WriteLine("Podchodzisz do Grega (zadania od niego dają dodatkowe złoto i XP):\n");
                        rozmawiajZGriegiem(gracz);
                    }
                    else
                    {
                        Przedmiot zepsutyMiecz = new Przedmiot
                        {
                            Slot = "Bron",
                            Nazwa = "Zepsuty drewniany miecz",
                            Cena = 5,
                            Atk = 5,
                            Def = 0,
                            HP = 0,
                            Mana = 0,
                            Kryt = 0
                        };
                        UstawZalozony(gracz, zepsutyMiecz);
                        gracz.BazowyAtak += zepsutyMiecz.Atk;
                        gracz.CalkowityAtak += zepsutyMiecz.Atk;
                        gracz.zloto += 75;

                        Console.WriteLine("Na dobry początek masz tutaj dodatkowe 75 złota i zepsuty drewniany miecz (+5 do ataku).");
                    }

                    ZapisGry.Zapisz(gracz);
                }

                Hub(gracz);
            }
        }
    }
