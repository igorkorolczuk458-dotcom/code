using System;
using System.IO;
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
            return JsonSerializer.Deserialize<bohater>(jsonString);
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
        public int AktywnyQuest { get; set; } = 0;
        public int ZabiteSlabeGhoule { get; set; } = 0;
        public int ZabiteGhoule { get; set; } = 0;
        public int ZabiteSilneGhoule { get; set; } = 0;
        public int ZabiteDowolneGhoule { get; set; } = 0;
        public int ZabiciUpadliRycerze { get; set; } = 0;
        public int ZabiciRycerzPrzysiegi { get; set; } = 0;
        public int ZabiciPaladyni {  get; set; }  = 0;

        public bool CzyZyje()
        {
            if (HP > 0) return true;
            else return false;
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
            if (HP > 0) return true;
            else return false;
        }
    }

    internal class Program
    {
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
                gracz.mana -= obecny.Mana;
                if (gracz.HP > gracz.BazoweMaxHP) gracz.HP = gracz.BazoweMaxHP;
            }

            
            Przedmiot nowy = new Przedmiot();
            nowy.Slot = slot;
            nowy.Nazwa = nazwa;
            nowy.Cena = cena;
            nowy.Atk = atk;
            nowy.Def = def;
            nowy.HP = hp;
            nowy.Mana = mana;
            nowy.Kryt = kryt;
            UstawZalozony(gracz, nowy);

            gracz.BazowyAtak += atk;
            gracz.CalkowityAtak += atk;
            gracz.defensywa += def;
            gracz.BazoweMaxHP += hp;
            gracz.HP += hp;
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

        // GŁÓWNA FUNKCJA KOWALA - wywoływana z Huba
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
        //========================
        //Koniec Funckji Z kowalem
        //========================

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
                Console.WriteLine("3. Statystyki postaci");
                Console.WriteLine("4. Zapisz i wyjdź z gry");
                Console.WriteLine("5. Przechadzka po mieście");
                Console.WriteLine("6. Usuń konto");
                Console.WriteLine("----------------------------------------");
                Console.Write("Twój wybór: ");

                string wybor = Console.ReadLine();

                if (wybor == "1")
                {
                    Console.WriteLine("\nWchodzisz do lochów. Co chcesz zrobić?");
                    Console.WriteLine("1. Poluj na ghoule");
                    Console.WriteLine("2. Zawalcz z BOSS'em (od 10 poziomu)");
                    Console.WriteLine("3. Wróć do HUBu");
                    Console.Write("Twój wybór: ");
                    string wyborLoch = Console.ReadLine();

                    if (wyborLoch == "1")
                    {
                        spawnerGhouli(gracz);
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
                }
                else if (wybor == "2")
                {
                    rozmawiajZGriegiem(gracz);
                }
                else if (wybor == "3")
                {
                    Console.WriteLine("\n--- STATYSTYKI ---");
                    Console.WriteLine($"Nick: {gracz.nick} ({gracz.klasa})");
                    Console.WriteLine($"Wyspa: {gracz.wyspa}");
                    Console.WriteLine($"Poziom: {gracz.level} ({gracz.xp}/100 XP)");
                    Console.WriteLine($"HP: {gracz.HP}/{gracz.BazoweMaxHP} | Mana: {gracz.mana}");
                    Console.WriteLine($"Atak: {gracz.CalkowityAtak} | Defensywa: {gracz.defensywa} | Złoto: {gracz.zloto}");
                    Console.WriteLine($"Mikstury - Leczenie: {gracz.mikstury.Leczenie} | Siła: {gracz.mikstury.Sila} | Szybkość: {gracz.mikstury.Szybkosc} | Defensywa: {gracz.mikstury.Defensywa}");
                    Console.WriteLine("--- ZAŁOŻONE PRZEDMIOTY ---");
                    Console.WriteLine($"Hełm: {(gracz.ekwipunek.Helm != null ? gracz.ekwipunek.Helm.Nazwa : "brak")}");
                    Console.WriteLine($"Klata: {(gracz.ekwipunek.Klata != null ? gracz.ekwipunek.Klata.Nazwa : "brak")}");
                    Console.WriteLine($"Spodnie: {(gracz.ekwipunek.Spodnie != null ? gracz.ekwipunek.Spodnie.Nazwa : "brak")}");
                    Console.WriteLine($"Buty: {(gracz.ekwipunek.Buty != null ? gracz.ekwipunek.Buty.Nazwa : "brak")}");
                    Console.WriteLine($"Broń: {(gracz.ekwipunek.Bron != null ? gracz.ekwipunek.Bron.Nazwa : "brak")}");
                    Console.WriteLine($"Artefakt: {(gracz.ekwipunek.Artefakt != null ? gracz.ekwipunek.Artefakt.Nazwa : "brak")}");
                    Console.WriteLine("------------------");
                }
                else if (wybor == "4")
                {
                    ZapisGry.Zapisz(gracz);
                    Console.WriteLine("\nPostęp gry został zapisany! Do zobaczenia!");
                    wHubie = false;
                }
                else if (wybor == "5")
                {
                    Console.WriteLine("\nPrzechadzasz się po mieście. Dokąd idziesz?");
                    Console.WriteLine("1. Kowal");
                    Console.WriteLine("2. Sklep z miksturami");
                    Console.WriteLine("3. Dom wiedźmy");
                    Console.WriteLine("4. Wróć do HUBu");
                    Console.Write("Twój wybór: ");
                    string wybor2 = Console.ReadLine();

                    switch (wybor2)
                    {
                        case "1":
                            Kowal(gracz);
                            break;

                        case "2":
                            {
                                bool wSklepie = true;
                                while (wSklepie)
                                {
                                    Console.WriteLine("\n===================================");
                                    Console.WriteLine("SKLEP Z MIKSTURAMI");
                                    Console.WriteLine("===================================");
                                    Console.WriteLine($"Twoje złoto: {gracz.zloto}");
                                    Console.WriteLine("-----------------------------------");
                                    Console.WriteLine($"1. Mikstura leczenia (+30 HP) --- 10 złota [Posiadasz: {gracz.mikstury.Leczenie}]");
                                    Console.WriteLine($"2. Mikstura siły --- 25 złota [Posiadasz: {gracz.mikstury.Sila}]");
                                    Console.WriteLine($"3. Mikstura szybkości --- 25 złota [Posiadasz: {gracz.mikstury.Szybkosc}]");
                                    Console.WriteLine($"4. Mikstura defensywy --- 25 złota [Posiadasz: {gracz.mikstury.Defensywa}]");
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

                                            Console.WriteLine($"Kupiono {ilosc} szt. za {kosztCalkowity} złota!");
                                        }
                                        else
                                        {
                                            Console.WriteLine($"Nie masz wystarczająco złota! Brakuje Ci {kosztCalkowity - gracz.zloto} złota.");
                                        }
                                    }
                                    else
                                    {
                                        Console.WriteLine("Nieprawidłowy wybór. Wybierz opcję od 1 do 5.");
                                    }
                                }
                                break;
                            }

                        case "3":
                            Console.WriteLine("Coming soon...");
                            break;
                        case "4":
                            Console.WriteLine("Wracasz do HUBu.");
                            break;
                        default:
                            Console.WriteLine("Nieprawidłowy wybór");
                            break;
                    }
                }
                else if (wybor == "6")
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nUWAGA! Ta operacja trwale usunie Twoją postać i cały postęp!");
                    Console.ResetColor();
                    Console.WriteLine("Czy na pewno chcesz usunąć konto? --- 1. Tak | 2. Nie");
                    Console.Write("Twój wybór: ");
                    string potwierdzenie = Console.ReadLine();

                    if (potwierdzenie == "1")
                    {
                        ZapisGry.UsunZapis();
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("\nTwoje konto zostało całkowicie usunięte. Gra zostanie teraz zamknięta.");
                        Console.ResetColor();
                        Thread.Sleep(1500);
                        Environment.Exit(0);
                    }
                    else
                    {
                        Console.WriteLine("\nAnulowano usuwanie konta. Wracasz do HUBu.");
                    }
                }
                else
                {
                    Console.WriteLine("Nieprawidłowy wybór, spróbuj ponownie.");
                }
            }
        }
        //==========================================
        //Spawner Ghouli
        //==========================================
        static void spawnerGhouli(bohater gracz)
        {
            Random losuj = new Random();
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

                Kolory($"\nZa ściany nagle wyłania się: {ghoul.Nazwa} (LVL: {ghoul.Level}, HP: {ghoul.HP})", ghoul.Kolor);

                int atakPrzedWalka = gracz.CalkowityAtak;
                bool uciekl = false;

                while (gracz.CzyZyje() && ghoul.CzyZyje())
                {
                    Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Twój Atak: {gracz.CalkowityAtak}");
                    Console.WriteLine("Wybierz akcję:");
                    Console.WriteLine("1. Atakuj mieczem");
                    Console.WriteLine("2. Uciekaj");
                    Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                    Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                    Console.WriteLine("5. Statystyki");
                    Console.WriteLine("6. Zapisz i wyjdź z gry");

                    string wybor = Console.ReadLine();

                    if (wybor == "1")
                    {
                        ghoul.HP -= gracz.CalkowityAtak;
                        int wyswietlaneHPGhoula = ghoul.HP;
                        if (wyswietlaneHPGhoula < 0) wyswietlaneHPGhoula = 0;

                        Console.WriteLine($"Machasz mieczem! {ghoul.Nazwa} obrywa za {gracz.CalkowityAtak} obr. (Zostało mu {wyswietlaneHPGhoula} HP)");

                        if (ghoul.CzyZyje())
                        {
                            int unik = losuj.Next(0, 2);
                            if (unik == 0)
                            {
                                gracz.HP -= ghoul.Atak;
                                int wyswietlaneHPGracza = gracz.HP;
                                if (wyswietlaneHPGracza < 0) wyswietlaneHPGracza = 0;

                                Console.WriteLine($"{ghoul.Nazwa} kontratakuje za {ghoul.Atak} obr.! Twoje HP: {wyswietlaneHPGracza}");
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
                            gracz.HP += 30;
                            if (gracz.HP > gracz.BazoweMaxHP) gracz.HP = gracz.BazoweMaxHP;

                            Console.Write("Pijesz potkę, która daje ci ");
                            Console.ForegroundColor = ConsoleColor.Green;
                            Console.Write("+30 HP! ");
                            Console.ResetColor();
                            Console.WriteLine($"Twoje HP: {gracz.HP}/{gracz.BazoweMaxHP}");
                        }
                        else
                        {
                            gracz.HP -= 5;
                            int wyswietlaneHPGracza = gracz.HP;
                            if (wyswietlaneHPGracza < 0) wyswietlaneHPGracza = 0;

                            Console.WriteLine($"Skończyły ci się potki! Będąc zajęty szukaniem, ghoul cię atakuje za 5 HP. Twoje HP: {wyswietlaneHPGracza}");
                        }
                    }
                    else if (wybor == "5")
                    {
                        Console.WriteLine($"Twój Level to: {gracz.level} ({gracz.xp}/100 XP), HP: {gracz.HP}/{gracz.BazoweMaxHP}, Mana: {gracz.mana}, Złoto: {gracz.zloto}");
                    }
                    else if (wybor == "6")
                    {
                        gracz.CalkowityAtak = atakPrzedWalka;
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

                    if (gracz.AktywnyQuest == 1)
                        Console.WriteLine($"Postęp zadania (1/5): {gracz.ZabiteSlabeGhoule}/3 Słabych ghouli.");
                    else if (gracz.AktywnyQuest == 2)
                        Console.WriteLine($"Postęp zadania (2/5): Słabe {gracz.ZabiteSlabeGhoule}/1 | Zwykłe {gracz.ZabiteGhoule}/1 | Silne {gracz.ZabiteSilneGhoule}/1");
                    else if (gracz.AktywnyQuest == 3)
                        Console.WriteLine($"Postęp zadania (3/5): Słabe {gracz.ZabiteSlabeGhoule}/1 | Zwykłe {gracz.ZabiteGhoule}/2 | Silne {gracz.ZabiteSilneGhoule}/3");
                    else if (gracz.AktywnyQuest == 4)
                        Console.WriteLine($"Postęp zadania (4/5): Zwykłe {gracz.ZabiteGhoule}/5 | Silne {gracz.ZabiteSilneGhoule}/5");
                    else if (gracz.AktywnyQuest == 5)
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

        static void WalkaZBossem(bohater gracz)
        {
            Random losuj = new Random();
            Przeciwnik boss = new Przeciwnik();
            boss.Nazwa = "BERU";
            boss.Level = 10;
            boss.HP = 300;
            boss.Atak = 22;
            boss.NagrodaXP = 250;
            boss.NagrodaZloto = 150;
            boss.Kolor = "czerwony";

            Console.WriteLine("\n========================================");
            Kolory($"Otwierają się wrota i widzisz BOSS'a : {boss.Nazwa} (LVL: {boss.Level}, HP: {boss.HP})", boss.Kolor);
            Console.WriteLine("========================================");

            int atakPrzedWalka = gracz.CalkowityAtak;
            bool pierwszyAtak = true;

            if (gracz.level < 20)
            {
                Console.WriteLine("Przestraszyłeś sie BOSS'a przez co bijesz o 25% słabiej");
                gracz.CalkowityAtak = (int)(atakPrzedWalka * 0.75);
            }

            while (gracz.CzyZyje() && boss.CzyZyje())
            {
                int wyswietlaneHPBossa = boss.HP;
                if (wyswietlaneHPBossa < 0) wyswietlaneHPBossa = 0;

                Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Twój Atak: {gracz.CalkowityAtak}");
                Console.WriteLine($"{boss.Nazwa} HP: {wyswietlaneHPBossa}");
                Console.WriteLine("Wybierz akcję:");
                Console.WriteLine("1. Atakuj mieczem");
                Console.WriteLine("2. Uciekaj do HUBu");
                Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                Console.WriteLine("5. Statystyki");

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
                        boss.HP -= gracz.CalkowityAtak;
                        wyswietlaneHPBossa = boss.HP;
                        if (wyswietlaneHPBossa < 0) wyswietlaneHPBossa = 0;

                        Console.WriteLine($"Uderzasz BOSS'a {boss.Nazwa} za {gracz.CalkowityAtak} obr! Zostało mu {wyswietlaneHPBossa} HP");
                    }

                    if (boss.CzyZyje())
                    {
                        int unik = losuj.Next(0, 3);
                        if (unik != 0)
                        {
                            gracz.HP -= boss.Atak;
                            int wyswietlaneHPGracza = gracz.HP;
                            if (wyswietlaneHPGracza < 0) wyswietlaneHPGracza = 0;

                            Console.WriteLine($"{boss.Nazwa} kontratakuje za {boss.Atak} obr.! Twoje HP: {wyswietlaneHPGracza}");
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
                        gracz.HP += 30;
                        if (gracz.HP > gracz.BazoweMaxHP) gracz.HP = gracz.BazoweMaxHP;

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
                    Console.WriteLine("\n--- STATYSTYKI ---");
                    Console.WriteLine($"Nick: {gracz.nick} ({gracz.klasa})");
                    Console.WriteLine($"Wyspa: {gracz.wyspa}");
                    Console.WriteLine($"Poziom: {gracz.level} ({gracz.xp}/100 XP)");
                    Console.WriteLine($"HP: {gracz.HP}/{gracz.BazoweMaxHP} | Mana: {gracz.mana}");
                    Console.WriteLine($"Atak: {gracz.CalkowityAtak} | Złoto: {gracz.zloto}");
                    Console.WriteLine($"Mikstury - Leczenie: {gracz.mikstury.Leczenie} | Siła: {gracz.mikstury.Sila} | Szybkość: {gracz.mikstury.Szybkosc} | Defensywa: {gracz.mikstury.Defensywa}");
                    Console.WriteLine("------------------");
                }
                else
                {
                    Console.WriteLine("To nie jest możliwe.");
                }
            }

            gracz.CalkowityAtak = atakPrzedWalka;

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
        static void ResetujLiczniki(bohater gracz)
        {
            gracz.ZabiteSlabeGhoule = 0;
            gracz.ZabiteGhoule = 0;
            gracz.ZabiteSilneGhoule = 0;
        }
        static void SpawnerRyczerzy(bohater gracz)
        {
            Random losuj = new Random();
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
                    Rycerz.Level = 500;
                    Rycerz.HP = 50;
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

                Kolory($"\nNagle z gleby wygrzebuje się: {Rycerz.Nazwa} (LVL: {Rycerz.Level}, HP: {Rycerz.HP})", Rycerz.Kolor);

                int atakPrzedWalka = gracz.CalkowityAtak;
                bool uciekl = false;

                while (gracz.CzyZyje() && Rycerz.CzyZyje())
                {
                    Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Twój Atak: {gracz.CalkowityAtak}");
                    Console.WriteLine("Wybierz akcję:");
                    Console.WriteLine("1. Atakuj mieczem");
                    Console.WriteLine("2. Uciekaj");
                    Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                    Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                    Console.WriteLine("5. Statystyki");
                    Console.WriteLine("6. Zapisz i wyjdź z gry");

                    string wybor = Console.ReadLine();

                    if (wybor == "1")
                    {
                        Rycerz.HP -= gracz.CalkowityAtak;
                        int wyswietlaneHPGhoula = Rycerz.HP;
                        if (wyswietlaneHPGhoula < 0) wyswietlaneHPGhoula = 0;

                        Console.WriteLine($"Machasz mieczem! {Rycerz.Nazwa} obrywa za {gracz.CalkowityAtak} obr. (Zostało mu {wyswietlaneHPGhoula} HP)");

                        if (Rycerz.CzyZyje())
                        {
                            int unik = losuj.Next(0, 2);
                            if (unik == 0)
                            {
                                gracz.HP -= Rycerz.Atak;
                                int wyswietlaneHPGracza = gracz.HP;
                                if (wyswietlaneHPGracza < 0) wyswietlaneHPGracza = 0;

                                Console.WriteLine($"{Rycerz.Nazwa} kontratakuje za {Rycerz.Atak} obr.! Twoje HP: {wyswietlaneHPGracza}");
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
                            gracz.HP += 30;
                            if (gracz.HP > gracz.BazoweMaxHP) gracz.HP = gracz.BazoweMaxHP;

                            Console.Write("Pijesz potkę, która daje ci ");
                            Console.ForegroundColor = ConsoleColor.Green;
                            Console.Write("+30 HP! ");
                            Console.ResetColor();
                            Console.WriteLine($"Twoje HP: {gracz.HP}/{gracz.BazoweMaxHP}");
                        }
                        else
                        {
                            gracz.HP -= 5;
                            int wyswietlaneHPGracza = gracz.HP;
                            if (wyswietlaneHPGracza < 0) wyswietlaneHPGracza = 0;

                            Console.WriteLine($"Skończyły ci się potki! Będąc zajęty szukaniem, ghoul cię atakuje za 5 HP. Twoje HP: {wyswietlaneHPGracza}");
                        }
                    }
                    else if (wybor == "5")
                    {
                        Console.WriteLine($"Twój Level to: {gracz.level} ({gracz.xp}/100 XP), HP: {gracz.HP}/{gracz.BazoweMaxHP}, Mana: {gracz.mana}, Złoto: {gracz.zloto}");
                    }
                    else if (wybor == "6")
                    {
                        gracz.CalkowityAtak = atakPrzedWalka;
                        ZapisGry.Zapisz(gracz);
                        Console.WriteLine("\nKoniec gry, Dziękujemy za granie!");
                        Environment.Exit(0);
                    }
                    else
                    {
                        Console.WriteLine("To nie jest możliwe.");
                    }
                }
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
        //==========================================
        //Questline Grega
        //==========================================
        static void rozmawiajZGriegiem(bohater gracz)
        {
            if (gracz.AktywnyQuest == 0)
            {
                PiszPowoli($"Greg: Witaj, {gracz.nick}! Zapoluj na ghoule w okolicy, a na pewno ci się to opłaci.");
                PiszPowoli("Greg: Twoim pierwszym zadaniem będzie zabicie 3 słabych ghouli.");
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine("Nagroda: 20 złota i 25 XP");
                Console.ResetColor();
                gracz.AktywnyQuest = 1;
                ResetujLiczniki(gracz);
                ZapisGry.Zapisz(gracz);
            }
            else if (gracz.AktywnyQuest == 1)
            {
                if (gracz.ZabiteSlabeGhoule >= 3)
                {
                    PiszPowoli($"Greg: Świetna robota, {gracz.nick}! Poradziłeś sobie z tymi bestiami.");
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine("Otrzymujesz nagrodę: +20 złota oraz +25 XP!");
                    Console.ResetColor();
                    gracz.zloto += 20;
                    gracz.xp += 25;
                    gracz.AktywnyQuest = 2;
                    ResetujLiczniki(gracz);
                    PiszPowoli($"Greg: Mam dla ciebie kolejne zadanie {gracz.nick}. Zabij po 1 ghoulu każdego typu.");
                    Console.WriteLine("Nagroda: 50 złota i 30 XP");
                    SprawdzAwans(gracz);
                    ZapisGry.Zapisz(gracz);
                }
                else
                {
                    PiszPowoli($"Greg: Wróć, gdy zabijesz 3 słabe ghoule ({gracz.ZabiteSlabeGhoule}/3).");
                }
            }
            else if (gracz.AktywnyQuest == 2)
            {
                if (gracz.ZabiteSlabeGhoule >= 1 && gracz.ZabiteGhoule >= 1 && gracz.ZabiteSilneGhoule >= 1)
                {
                    PiszPowoli("Greg: Gratulacje za wykonanie 2 mojego zadania! Jeszcze tylko 3 i jesteś wolny, za ukończenie wszystkich dostaniesz dostęp do mapy.");
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine("Otrzymujesz nagrodę: +50 złota oraz +30 XP!");
                    Console.ResetColor();
                    gracz.zloto += 50;
                    gracz.xp += 30;
                    gracz.AktywnyQuest = 3;
                    ResetujLiczniki(gracz);
                    PiszPowoli("Greg: Zabij 3 silnych ghouli, 2 zwykłych i 1 słabego ghoula.");
                    Console.WriteLine("Nagroda: 75 złota i 40 XP");
                    SprawdzAwans(gracz);
                    ZapisGry.Zapisz(gracz);
                }
                else
                {
                    PiszPowoli($"Greg: Brakuje ci jeszcze celów (Słabe: {gracz.ZabiteSlabeGhoule}/1, Zwykłe: {gracz.ZabiteGhoule}/1, Silne: {gracz.ZabiteSilneGhoule}/1).");
                }
            }
            else if (gracz.AktywnyQuest == 3)
            {
                if (gracz.ZabiteSlabeGhoule >= 1 && gracz.ZabiteGhoule >= 2 && gracz.ZabiteSilneGhoule >= 3)
                {
                    PiszPowoli("Greg: Wykonałeś już 3 zadania ode mnie, jesteś coraz bliżej końca! Czy wiedziałeś, że magowie zadają 2x mniej obrażeń ghoulom?");
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine("Otrzymujesz nagrodę: +75 złota oraz +40 XP!");
                    Console.ResetColor();
                    gracz.zloto += 75;
                    gracz.xp += 40;
                    gracz.AktywnyQuest = 4;
                    ResetujLiczniki(gracz);
                    PiszPowoli("Greg: Zabij 5 silnych ghouli i 5 zwykłych ghouli.");
                    Console.WriteLine("Nagroda: 100 złota i 50 XP");
                    SprawdzAwans(gracz);
                    ZapisGry.Zapisz(gracz);
                }
                else
                {
                    PiszPowoli($"Greg: Jeszcze nie skończyłeś (Słabe: {gracz.ZabiteSlabeGhoule}/1, Zwykłe: {gracz.ZabiteGhoule}/2, Silne: {gracz.ZabiteSilneGhoule}/3).");
                }
            }
            else if (gracz.AktywnyQuest == 4)
            {
                if (gracz.ZabiteGhoule >= 5 && gracz.ZabiteSilneGhoule >= 5)
                {
                    PiszPowoli("Greg: Już powoli zbliżamy się ku końcowi. Co zamierzasz zrobić po ukończeniu moich zadań? Udać się na inne wyspy czy dokończyć tę?");
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine("Otrzymujesz nagrodę: +100 złota oraz +50 XP!");
                    Console.ResetColor();
                    gracz.zloto += 100;
                    gracz.xp += 50;
                    gracz.AktywnyQuest = 5;
                    ResetujLiczniki(gracz);
                    PiszPowoli("Greg: Ostatnie zadanie: zabij 10 silnych ghouli, 10 zwykłych ghouli i 10 słabych ghouli.");
                    Console.WriteLine("Nagroda: 3 potki każdego rodzaju oraz Mapa");
                    SprawdzAwans(gracz);
                    ZapisGry.Zapisz(gracz);
                }
                else
                {
                    PiszPowoli($"Greg: Brakuje ci jeszcze ghouli (Zwykłe: {gracz.ZabiteGhoule}/5, Silne: {gracz.ZabiteSilneGhoule}/5).");
                }
            }
            else if (gracz.AktywnyQuest == 5)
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
                    gracz.AktywnyQuest = 6;
                    ZapisGry.Zapisz(gracz);
                }
                else
                {
                    PiszPowoli($"Greg: To ostatnie zadanie! (Słabe: {gracz.ZabiteSlabeGhoule}/10, Zwykłe: {gracz.ZabiteGhoule}/10, Silne: {gracz.ZabiteSilneGhoule}/10).");
                }
            }
            else
            {
                PiszPowoli("Greg: Nie mam już dla ciebie więcej zadań, bohaterze!");
            }
        }
        //==========================================
        //Questline Wiedźmy
        //==========================================
        static void Wiedzma(bohater gracz)
        {
            if(gracz.level < 15)
            {
                PiszPowoli("Nie jesteś wart mego czasu wynocha albo cię zamienie w ghoula");
                Hub(gracz);
            }
            else
            {
                string wybor = Console.ReadLine();
                PiszPowoli("Witaj plebsie, Mam dla ciebie opłacalne zadanie czy chcesz się jego podjąć? | 1.Tak \t2.Nie");
                if (wybor == "1")
                {
                    PiszPowoli("Dobrze, twoim zadaniem będzie zabicie 5 Upadłych Rycerzy");
                }
            }

        }






        //==========================================
        //Funkcja zmiany kolorów
        //==========================================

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
        //==========================================
        //Głowna Funkcja
        //==========================================

        static void Main(string[] args)
        {
            bohater gracz = ZapisGry.Wczytaj();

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
                string wybor = Console.ReadLine();
                gracz.Samouczek = true;

                if (wybor == "1")
                {
                    Console.WriteLine("Świetny wybór! Zanim ruszysz na pole bitwy, pokażę Ci, jak przetrwać.");
                    Thread.Sleep(1500);
                    Console.Clear();
                    Console.WriteLine("Masz tu drewniany miecz, który da ci +10 do ataku.");
                    gracz.CalkowityAtak = gracz.BazowyAtak + 10;
                    Console.WriteLine("Przejdziemy teraz do zabijania ghouli.");
                    Thread.Sleep(1000);
                    Console.WriteLine("Choć może zanim do tego przejdziemy, podejdź do Grega i weź zadanie na zabijanie ghouli (Zadania dają dodatkowego expa oraz złoto).");
                    rozmawiajZGriegiem(gracz);
                }
                else
                {
                    Console.WriteLine("Na dobry początek masz tutaj dodatkowe 75 złota i zepsuty drewniany miecz (+5 do ataku).");
                    gracz.CalkowityAtak = gracz.BazowyAtak + 5;
                    gracz.zloto += 75;
                }

                ZapisGry.Zapisz(gracz);
            }

            Hub(gracz);
        }
    }
}
