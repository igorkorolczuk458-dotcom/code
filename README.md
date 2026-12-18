using System;
using System.Collections.Generic;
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
        public Przedmiot Artefakt2 { get; set; }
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
        public bool ZabityBossKasyna { get; set; } = false;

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
            double redukcja = defensywaGracza * 0.0003;
            return Math.Min(0.80, redukcja);
        }

        static int ObliczObrazenia(int atakPrzeciwnika, int defensywaGracza)
        {
            double redukcja = PobierzRedukcjeObrony(defensywaGracza);
            int otrzymaneObrazenia = (int)Math.Round(atakPrzeciwnika * (1.0 - redukcja));
            return Math.Max(1, otrzymaneObrazenia);
        }

        static int PobierzSzanseNaKryt(bohater gracz)
        {
            int szansa = 5;
            if (gracz.ekwipunek.Bron != null) szansa += gracz.ekwipunek.Bron.Kryt;
            if (gracz.ekwipunek.Artefakt != null) szansa += gracz.ekwipunek.Artefakt.Kryt;
            if (gracz.ekwipunek.Artefakt2 != null) szansa += gracz.ekwipunek.Artefakt2.Kryt;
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
            Console.WriteLine($"  Hełm:       {gracz.ekwipunek.Helm?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Klata:      {gracz.ekwipunek.Klata?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Spodnie:    {gracz.ekwipunek.Spodnie?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Buty:       {gracz.ekwipunek.Buty?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Broń:       {gracz.ekwipunek.Bron?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Artefakt 1: {gracz.ekwipunek.Artefakt?.Nazwa ?? "Brak"}");
            Console.WriteLine($"  Artefakt 2: {gracz.ekwipunek.Artefakt2?.Nazwa ?? "Brak"}");
            Console.WriteLine("----------------------------------------");
            Console.WriteLine($"MIKSTURY: Leczenie: {gracz.mikstury.Leczenie} | Siła: {gracz.mikstury.Sila} | Szybkość: {gracz.mikstury.Szybkosc} | Defensywa: {gracz.mikstury.Defensywa}");
            Console.WriteLine("========================================");
        }

        // =====================================================================
        //                            EKWIPUNEK
        // =====================================================================
        static string StatyPrzedmiotu(Przedmiot p)
        {
            var staty = new List<string>();
            if (p.Atk != 0) staty.Add($"Atk:{p.Atk}");
            if (p.Def != 0) staty.Add($"Def:{p.Def}");
            if (p.HP != 0) staty.Add($"HP:{p.HP}");
            if (p.Mana != 0) staty.Add($"Mana:{p.Mana}");
            if (p.Kryt != 0) staty.Add($"Kryt:{p.Kryt}%");
            return string.Join(" ", staty);
        }

        static void PokazEkwipunek(bohater gracz)
        {
            var e = gracz.ekwipunek;
            const int szerokoscLewej = 48;

            var lewa = new List<(string Tekst, ConsoleColor Kolor)>();

            void Naglowek(string t) => lewa.Add(($"--- {t} ---", ConsoleColor.Yellow));
            void Slot(string etykieta, Przedmiot p)
            {
                if (p == null)
                {
                    lewa.Add(($"{etykieta,-10}: Brak", ConsoleColor.DarkGray));
                    lewa.Add(("", ConsoleColor.Gray));
                }
                else
                {
                    lewa.Add(($"{etykieta,-10}: {p.Nazwa}", ConsoleColor.Cyan));
                    lewa.Add(($"            {StatyPrzedmiotu(p)}", ConsoleColor.Gray));
                }
            }

            Naglowek("PANCERZ");
            Slot("Hełm", e.Helm);
            Slot("Klata", e.Klata);
            Slot("Spodnie", e.Spodnie);
            Slot("Buty", e.Buty);
            Naglowek("BROŃ");
            Slot("Broń", e.Bron);
            Naglowek("ARTEFAKTY");
            Slot("Artefakt 1", e.Artefakt);
            Slot("Artefakt 2", e.Artefakt2);

            var wszystkie = new[] { e.Helm, e.Klata, e.Spodnie, e.Buty, e.Bron, e.Artefakt, e.Artefakt2 };
            int sumaAtk = 0, sumaDef = 0, sumaHP = 0, sumaMana = 0, sumaKryt = 0;
            foreach (var p in wszystkie)
            {
                if (p == null) continue;
                sumaAtk += p.Atk;
                sumaDef += p.Def;
                sumaHP += p.HP;
                sumaMana += p.Mana;
                sumaKryt += p.Kryt;
            }

            var prawa = new List<string>
            {
                "--- BONUSY ---",
                $"Atak:    +{sumaAtk}",
                $"Obrona:  +{sumaDef}",
                $"HP:      +{sumaHP}",
                $"Mana:    +{sumaMana}",
                $"Kryt:    +{sumaKryt}%",
                "",
                "--- MIKSTURY ---",
                $"Leczenie:  {gracz.mikstury.Leczenie}",
                $"Siła:      {gracz.mikstury.Sila}",
                $"Szybkość:  {gracz.mikstury.Szybkosc}",
                $"Defensywa: {gracz.mikstury.Defensywa}",
                "",
                $"Złoto: {gracz.zloto}"
            };

            Console.WriteLine("\n==================================================================================");
            Console.WriteLine("                                    EKWIPUNEK                                     ");
            Console.WriteLine("==================================================================================");

            int wiersze = Math.Max(lewa.Count, prawa.Count);
            for (int i = 0; i < wiersze; i++)
            {
                if (i < lewa.Count)
                {
                    Console.ForegroundColor = lewa[i].Kolor;
                    Console.Write(lewa[i].Tekst.PadRight(szerokoscLewej));
                }
                else
                {
                    Console.Write(new string(' ', szerokoscLewej));
                }

                Console.ResetColor();
                Console.Write("| ");

                if (i < prawa.Count)
                {
                    if (prawa[i].StartsWith("---")) Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.Write(prawa[i]);
                }
                Console.ResetColor();
                Console.WriteLine();
            }

            Console.WriteLine("==================================================================================");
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
                case "Artefakt2": return gracz.ekwipunek.Artefakt2;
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
                case "Artefakt2": gracz.ekwipunek.Artefakt2 = p; break;
                default: gracz.ekwipunek.Artefakt = p; break;
            }
        }

        static void Kup(bohater gracz, string slot, string nazwa, int cena, int atk, int def, int hp, int mana, int kryt)
        {
            if (slot == "Artefakt")
            {
                var e = gracz.ekwipunek;

                if ((e.Artefakt != null && e.Artefakt.Nazwa == nazwa) ||
                    (e.Artefakt2 != null && e.Artefakt2.Nazwa == nazwa))
                {
                    Console.WriteLine("Już masz ten artefakt założony.");
                    return;
                }

                if (e.Artefakt == null) slot = "Artefakt";
                else if (e.Artefakt2 == null) slot = "Artefakt2";
                else
                {
                    Console.WriteLine("Masz już 2 artefakty. Który chcesz zastąpić?");
                    Console.WriteLine($"1. {e.Artefakt.Nazwa}");
                    Console.WriteLine($"2. {e.Artefakt2.Nazwa}");
                    Console.WriteLine("0. Anuluj");
                    string w = Console.ReadLine()?.Trim();

                    if (w == "1") slot = "Artefakt";
                    else if (w == "2") slot = "Artefakt2";
                    else
                    {
                        Console.WriteLine("Anulowano zakup.");
                        return;
                    }
                }
            }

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
        static void SklepZMiksturami(bohater gracz)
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

        // =====================================================================
        //                CHATKA WIEDŹMY, KASYNO I DZIELNICA SKLEPOWA
        // =====================================================================
        static void ChatkaWiedzmy(bohater gracz)
        {
            bool wChatce = true;
            while (wChatce)
            {
                Console.Clear();
                Console.WriteLine("========================================");
                Console.WriteLine("             CHATKA WIEDŹMY             ");
                Console.WriteLine("========================================");
                Console.WriteLine("W powietrzu unosi się zapach ziół i dymu. Przy bulgoczącym kotle stoi Wiedźma.");
                Console.WriteLine("----------------------------------------");
                Console.WriteLine("1. Podejdź do Wiedźmy i porozmawiaj o zadaniach (od 15 poziomu)");
                Console.WriteLine("0. Wyjdź z chatki");
                Console.Write("\nTwój wybór: ");

                string wybor = Console.ReadLine()?.Trim();
                if (wybor == "1")
                {
                    Console.WriteLine();
                    Wiedzma(gracz);
                    Console.WriteLine("\nNaciśnij dowolny klawisz...");
                    Console.ReadKey();
                }
                else if (wybor == "0")
                {
                    wChatce = false;
                }
                else
                {
                    Console.WriteLine("Nieprawidłowy wybór.");
                    Console.ReadKey();
                }
            }
        }

        static void KasynoDzordza(bohater gracz)
        {
            bool wKasynie = true;
            while (wKasynie)
            {
                Console.Clear();
                Console.WriteLine("========================================");
                Console.WriteLine("           KASYNO POD SIÓDEMKĄ          ");
                Console.WriteLine("========================================");
                PokazZloto(gracz);
                Console.WriteLine("Wszędzie migają neony, a w kącie przy złotym automacie siedzi DZORDZO777 i ostro kręci bębnami.");
                Console.WriteLine("----------------------------------------");
                Console.WriteLine("1. Podejdź do automatu i zagraj / pogadaj z DZORDZO777 (od 50 poziomu)");
                Console.WriteLine("0. Wyjdź z kasyna");
                Console.Write("\nTwój wybór: ");

                string wybor = Console.ReadLine()?.Trim();
                if (wybor == "1")
                {
                    Console.Clear();
                    Console.WriteLine("Podchodzisz do migającego automatu, przy którym siedzi DZORDZO777...\n");
                    DzordzoAutomaty(gracz);
                    Console.WriteLine("\nNaciśnij dowolny klawisz...");
                    Console.ReadKey();
                }
                else if (wybor == "0")
                {
                    wKasynie = false;
                }
                else
                {
                    Console.WriteLine("Nieprawidłowy wybór.");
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
                Console.WriteLine("3. Chatka Wiedźmy");
                Console.WriteLine("4. Kasyno");
                Console.WriteLine("0. Wróć do HUBu");
                Console.Write("\nTwój wybór: ");

                switch (Console.ReadLine()?.Trim())
                {
                    case "1": Kowal(gracz); break;
                    case "2": SklepZMiksturami(gracz); break;
                    case "3": ChatkaWiedzmy(gracz); break;
                    case "4": KasynoDzordza(gracz); break;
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
                Console.WriteLine("2. Skorzystaj z mapy");
                Console.WriteLine("3. Porozmawiaj z Gregiem");
                Console.WriteLine("4. Statystyki postaci i ekwipunek");
                Console.WriteLine("5. Przejście do dzielnicy sklepowej");
                Console.WriteLine("6. Zapisz i wyjdź z gry");
                Console.WriteLine("7. Usuń konto");
                Console.WriteLine("E. Ekwipunek");
                Console.WriteLine("----------------------------------------");
                Console.Write("Twój wybór: ");

                string wybor = Console.ReadLine()?.Trim();

                if (wybor == "1")
                {
                    Console.WriteLine("\nWchodzisz do lochów. Co chcesz zrobić?");
                    Console.WriteLine("1. Poluj na ghoule");
                    Console.WriteLine("2. Zawalcz z BOSS'em BERU (od 10 poziomu)");
                    Console.WriteLine("3. Poluj na martwych rycerzy (od 15 poziomu)");
                    Console.WriteLine("4. Zawalcz z Dowódcą Rycerzy (od 30 poziomu)");
                    Console.WriteLine("5. Wejdź do Kasyna z Zombie (od 77 poziomu)");
                    Console.WriteLine("6. Zawalcz z Bossem Kasyna (od 85 poziomu)");
                    Console.WriteLine("7. Wróć do HUBu");
                    Console.Write("Twój wybór: ");
                    string wyborLoch = Console.ReadLine()?.Trim();

                    if (wyborLoch == "1")
                    {
                        if (gracz.ZabiteDowolneGhoule >= 100)
                        {
                            Console.WriteLine("\nCZY CHCESZ ZAWALCZYC Z \"BERU\"?");
                            Console.WriteLine("1. Tak");
                            Console.WriteLine("2. Nie, chcę dalej polować na ghoule");
                            Console.Write("Twój wybór: ");
                            string wyborBoss = Console.ReadLine()?.Trim();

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
                            Console.WriteLine($"\nMusisz mieć minimum 15 poziom, aby walczyć z martwymi rycerzy! (Twój poziom: {gracz.level})");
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
                    else if (wyborLoch == "5")
                    {
                        if (gracz.level >= 77)
                        {
                            SpawnerZombie(gracz);
                        }
                        else
                        {
                            Console.ForegroundColor = ConsoleColor.Red;
                            Console.WriteLine($"\nMusisz mieć minimum 77 poziom, aby wejść do Kasyna! (Twój poziom: {gracz.level})");
                            Console.ResetColor();
                        }
                    }
                    else if (wyborLoch == "6")
                    {
                        if (gracz.level >= 85)
                        {
                            OgromnyAutomat(gracz);
                        }
                        else
                        {
                            Console.ForegroundColor = ConsoleColor.Red;
                            Console.WriteLine($"\nMusisz mieć minimum 85 poziom, aby wyzwać Bossa Kasyna! (Twój poziom: {gracz.level})");
                            Console.ResetColor();
                        }
                    }
                    else if (wyborLoch == "7")
                    {
                        Console.WriteLine("Wracasz do HUBu.");
                    }
                    else
                    {
                        Console.WriteLine("Nieprawidłowy wybór w lochach.");
                    }
                }
                else if (wybor == "2")
                {
                    if (gracz.ZakonczonyQuestlineGrega == true && gracz.ZakonczonyQuestlineWiedzmy == true && gracz.ZakonczonyQuestlineDzordzo == true)
                    {
                        Console.WriteLine("\nMAPA");
                        Console.WriteLine("1. Wyspa Adriana Nowaka Żalno");
                        Console.WriteLine("2. Wyspa Pawła Zduniaka");
                        Console.Write("Naciśnij Enter, aby wrócić do HUBu...");
                        Console.ReadLine();
                    }
                    else
                    {
                        Console.WriteLine("Zanim zaczniesz pływać na inne wyspy najpierw skończ wszystkie questy z tej wyspy");
                    }
                }
                else if (wybor == "3")
                {
                    Console.WriteLine();
                    rozmawiajZGriegiem(gracz);
                }
                else if (wybor == "4")
                {
                    PokazStatystyki(gracz);
                }
                else if (wybor != null && wybor.Equals("e", StringComparison.OrdinalIgnoreCase))
                {
                    PokazEkwipunek(gracz);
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
                    if (Console.ReadLine()?.Trim() == "1")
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
        //                         WSPÓLNY SYSTEM WALKI
        // =====================================================================
        class UstawieniaWalki
        {
            public int UnikBazowy = 50;
            public int UnikZMikstura = 75;
            public bool MagOslabiony = false;
            public int LvlBezStrachu = 0;
            public int LvlPierwszeChybienie = 0;
            public bool KaraZaPustaMiksture = false;
            public bool MoznaZapisac = false;
            public string OpisAtaku = "Atakujesz!";
            public string OpisUcieczki = "Uciekasz w popłochu!";
        }

        static void AtakPrzeciwnika(bohater gracz, Przeciwnik wrog, int szansaUniku)
        {
            if (losuj.Next(1, 101) > szansaUniku)
            {
                int otrzymaneObrazenia = ObliczObrazenia(wrog.Atak, gracz.defensywa);
                int zablokowane = wrog.Atak - otrzymaneObrazenia;

                gracz.HP -= otrzymaneObrazenia;
                int wyswietlaneHPGracza = Math.Max(0, gracz.HP);

                if (zablokowane > 0)
                    Console.WriteLine($"{wrog.Nazwa} kontratakuje za {otrzymaneObrazenia} obr. (zablokowano {zablokowane} obr.)! Twoje HP: {wyswietlaneHPGracza}");
                else
                    Console.WriteLine($"{wrog.Nazwa} kontratakuje za {otrzymaneObrazenia} obr.! Twoje HP: {wyswietlaneHPGracza}");
            }
            else
            {
                Console.WriteLine("Uniknąłeś ataku!");
            }
        }

        static string Walka(bohater gracz, Przeciwnik wrog, UstawieniaWalki u)
        {
            int atakPrzedWalka = gracz.CalkowityAtak;
            int defensywaPrzedWalka = gracz.defensywa;
            bool pierwszyAtak = u.LvlPierwszeChybienie > 0 && gracz.level < u.LvlPierwszeChybienie;
            bool aktywnaSzybkosc = false;

            if (u.LvlBezStrachu > 0 && gracz.level < u.LvlBezStrachu)
            {
                Console.WriteLine("Przestraszyłeś się BOSS'a przez co bijesz o 25% słabiej");
                gracz.CalkowityAtak = (int)(atakPrzedWalka * 0.75);
            }

            while (gracz.CzyZyje() && wrog.CzyZyje())
            {
                int szansaUniku = aktywnaSzybkosc ? u.UnikZMikstura : u.UnikBazowy;

                Console.WriteLine($"\nTwoje HP: {gracz.HP} / {gracz.BazoweMaxHP} | Atak: {gracz.CalkowityAtak} | Def: {gracz.defensywa} | Unik: {szansaUniku}%");
                Console.WriteLine($"{wrog.Nazwa} HP: {Math.Max(0, wrog.HP)}");
                Console.WriteLine("Wybierz akcję:");
                Console.WriteLine("1. Atakuj mieczem");
                Console.WriteLine("2. Uciekaj");
                Console.WriteLine($"3. Wypij miksturę siły [Posiadasz: {gracz.mikstury.Sila}]");
                Console.WriteLine($"4. Wypij miksturę leczenia (+30 HP) [Posiadasz: {gracz.mikstury.Leczenie}]");
                Console.WriteLine($"5. Wypij miksturę defensywy [Posiadasz: {gracz.mikstury.Defensywa}]");
                Console.WriteLine($"6. Wypij miksturę szybkości [Posiadasz: {gracz.mikstury.Szybkosc}]");
                Console.WriteLine("7. Statystyki");
                Console.WriteLine("E. Ekwipunek");
                if (u.MoznaZapisac) Console.WriteLine("8. Zapisz i wyjdź z gry");

                string wybor = Console.ReadLine()?.Trim();

                if (wybor == "1")
                {
                    if (pierwszyAtak)
                    {
                        Console.WriteLine("Pudłujesz całkowicie pierwsze uderzenie");
                        pierwszyAtak = false;
                    }
                    else
                    {
                        int zadaneObrazenia = ObliczAtakGracza(gracz, out bool czyKrytyk);
                        if (u.MagOslabiony && gracz.klasa == "Mag")
                        {
                            zadaneObrazenia = Math.Max(1, zadaneObrazenia / 2);
                        }

                        wrog.HP -= zadaneObrazenia;

                        if (czyKrytyk)
                        {
                            Console.ForegroundColor = ConsoleColor.Yellow;
                            Console.Write("KRYTYK! (1.5x) ");
                            Console.ResetColor();
                        }
                        Console.WriteLine($"{u.OpisAtaku} {wrog.Nazwa} obrywa za {zadaneObrazenia} obr. (Zostało mu {Math.Max(0, wrog.HP)} HP)");
                    }

                    if (wrog.CzyZyje())
                    {
                        AtakPrzeciwnika(gracz, wrog, szansaUniku);
                    }
                }
                else if (wybor == "2")
                {
                    Console.WriteLine(u.OpisUcieczki);
                    gracz.CalkowityAtak = atakPrzedWalka;
                    gracz.defensywa = defensywaPrzedWalka;
                    return "ucieczka";
                }
                else if (wybor == "3")
                {
                    if (gracz.mikstury.Sila > 0)
                    {
                        gracz.mikstury.Sila--;
                        gracz.CalkowityAtak += (int)(gracz.CalkowityAtak * 0.25);
                        Console.WriteLine($"Czujesz się jakbyś był silniejszy. Twój atak wzrósł do {gracz.CalkowityAtak}!");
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

                        Console.Write("Pijesz miksturę, która daje ci ");
                        Console.ForegroundColor = ConsoleColor.Green;
                        Console.Write("+30 HP! ");
                        Console.ResetColor();
                        Console.WriteLine($"Twoje HP: {gracz.HP}/{gracz.BazoweMaxHP}");
                    }
                    else if (u.KaraZaPustaMiksture)
                    {
                        gracz.HP -= 5;
                        Console.WriteLine($"Skończyły ci się mikstury! Będąc zajęty szukaniem, {wrog.Nazwa} cię atakuje za 5 HP. Twoje HP: {Math.Max(0, gracz.HP)}");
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
                    if (aktywnaSzybkosc)
                    {
                        Console.WriteLine("Mikstura szybkości już na Ciebie działa!");
                    }
                    else if (gracz.mikstury.Szybkosc > 0)
                    {
                        gracz.mikstury.Szybkosc--;
                        aktywnaSzybkosc = true;
                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.WriteLine($"Wypijasz miksturę szybkości! Twoja szansa na unik wzrosła do {u.UnikZMikstura}% na czas tej walki!");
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
                else if (wybor != null && wybor.Equals("e", StringComparison.OrdinalIgnoreCase))
                {
                    PokazEkwipunek(gracz);
                }
                else if (wybor == "8" && u.MoznaZapisac)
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

            return gracz.CzyZyje() ? "wygrana" : "przegrana";
        }

        static void PokazNaglowekWalki(string tekst, string kolor)
        {
            Console.WriteLine("=====================================================================");
            Kolory("\n" + tekst, kolor);
            Console.WriteLine("=====================================================================");
        }

        static void NagrodaZaWalke(bohater gracz, int xp, int zloto)
        {
            gracz.xp += xp;
            gracz.zloto += zloto;
        }

        // =====================================================================
        //                           SPAWNER GHOULI
        // =====================================================================
        static Przeciwnik LosujGhoula()
        {
            switch (losuj.Next(1, 4))
            {
                case 1:
                    return new Przeciwnik { Nazwa = "Słaby ghoul", Level = 1, HP = 30, Atak = 3, NagrodaXP = 15, NagrodaZloto = 2, Kolor = "bialy" };
                case 2:
                    return new Przeciwnik { Nazwa = "Ghoul", Level = 2, HP = 50, Atak = 5, NagrodaXP = 25, NagrodaZloto = 4, Kolor = "zielony" };
                default:
                    return new Przeciwnik { Nazwa = "Silny Ghoul", Level = 3, HP = 75, Atak = 8, NagrodaXP = 40, NagrodaZloto = 8, Kolor = "czerwony" };
            }
        }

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

            var ustawienia = new UstawieniaWalki
            {
                UnikBazowy = 50,
                UnikZMikstura = 75,
                MagOslabiony = true,
                KaraZaPustaMiksture = true,
                MoznaZapisac = true
            };

            bool chec = true;
            while (gracz.CzyZyje() && chec)
            {
                Przeciwnik ghoul = LosujGhoula();
                PokazNaglowekWalki($"Za ścianą nagle wyłania się: {ghoul.Nazwa} (LVL: {ghoul.Level}, HP: {ghoul.HP})", ghoul.Kolor);

                string wynik = Walka(gracz, ghoul, ustawienia);

                if (wynik == "przegrana")
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nUmarłeś...");
                    Console.ResetColor();
                    Console.WriteLine("Może następnym razem się uda.");
                    return;
                }

                if (wynik == "wygrana")
                {
                    Console.WriteLine("\n========================================");
                    NagrodaZaWalke(gracz, ghoul.NagrodaXP, ghoul.NagrodaZloto);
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
                string wybor2 = Console.ReadLine()?.Trim();

                if (wybor2 == "2")
                {
                    if (gracz.level < 5)
                    {
                        Console.WriteLine("Niestety, dopóki nie wbijesz lvl 5, nie możemy ci pozwolić wyjść.");
                        if (gracz.mikstury.Leczenie == 0 && wynik != "ucieczka")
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
        //                      BOSSOWIE (BERU, DOWÓDCA, AUTOMAT)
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

            var ustawienia = new UstawieniaWalki
            {
                UnikBazowy = 33,
                UnikZMikstura = 65,
                LvlBezStrachu = 20,
                LvlPierwszeChybienie = 30,
                OpisAtaku = "Uderzasz BOSS'a!",
                OpisUcieczki = "Obsrałeś Gacie uciekasz do HUBa"
            };

            string wynik = Walka(gracz, boss, ustawienia);

            if (wynik == "przegrana")
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"\nUmarłeś w walce z {boss.Nazwa}...");
                Console.ResetColor();
            }
            else if (wynik == "wygrana")
            {
                Console.WriteLine("\n========================================");
                NagrodaZaWalke(gracz, boss.NagrodaXP, boss.NagrodaZloto);
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine($"Pokonałeś BOSS'a {boss.Nazwa}! Zdobywasz {boss.NagrodaXP} XP oraz {boss.NagrodaZloto} złota.");
                Console.ResetColor();
                SprawdzAwans(gracz);
                ZapisGry.Zapisz(gracz);
                Console.WriteLine("========================================");
            }
        }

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

            var ustawienia = new UstawieniaWalki
            {
                UnikBazowy = 33,
                UnikZMikstura = 65,
                LvlBezStrachu = 70,
                LvlPierwszeChybienie = 80,
                OpisAtaku = "Uderzasz BOSS'a!",
                OpisUcieczki = "Obsrałeś Gacie uciekasz do HUBa"
            };

            string wynik = Walka(gracz, boss, ustawienia);

            if (wynik == "przegrana")
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"\nUmarłeś w walce z {boss.Nazwa}...");
                Console.ResetColor();
            }
            else if (wynik == "wygrana")
            {
                Console.WriteLine("\n========================================");
                NagrodaZaWalke(gracz, boss.NagrodaXP, boss.NagrodaZloto);
                gracz.PokonanyDowodcaRycerzy = true;
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine($"Pokonałeś BOSS'a {boss.Nazwa}! Zdobywasz {boss.NagrodaXP} XP oraz {boss.NagrodaZloto} złota.");
                Console.ResetColor();
                SprawdzAwans(gracz);
                ZapisGry.Zapisz(gracz);
                Console.WriteLine("========================================");
            }
        }

        static void OgromnyAutomat(bohater gracz)
        {
            Przeciwnik boss = new Przeciwnik
            {
                Nazwa = "OGROMNY AUTOMAT",
                Level = 90,
                HP = 20000,
                Atak = 350,
                NagrodaXP = 600,
                NagrodaZloto = 400,
                Kolor = "czerwony"
            };

            Console.WriteLine("\n========================================");
            Kolory($"Neony gasną, bębny zaczynają wirować i z cienia wyłania się BOSS KASYNA : {boss.Nazwa} (LVL: {boss.Level}, HP: {boss.HP})", boss.Kolor);
            Console.WriteLine("========================================");

            var ustawienia = new UstawieniaWalki
            {
                UnikBazowy = 33,
                UnikZMikstura = 65,
                LvlBezStrachu = 95,
                OpisAtaku = "Uderzasz BOSS'a!",
                OpisUcieczki = "Wiejesz z kasyna, zanim automat wypluje Cię razem z żetonami!"
            };

            string wynik = Walka(gracz, boss, ustawienia);

            if (wynik == "przegrana")
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"\nUmarłeś w walce z {boss.Nazwa}...");
                Console.ResetColor();
            }
            else if (wynik == "wygrana")
            {
                Console.WriteLine("\n========================================");
                NagrodaZaWalke(gracz, boss.NagrodaXP, boss.NagrodaZloto);
                gracz.ZabityBossKasyna = true;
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

            var ustawienia = new UstawieniaWalki
            {
                UnikBazowy = 50,
                UnikZMikstura = 75,
                KaraZaPustaMiksture = true,
                MoznaZapisac = true,
                OpisAtaku = "Machasz mieczem!"
            };

            bool chec = true;
            while (gracz.CzyZyje() && chec)
            {
                Przeciwnik rycerz;
                switch (losuj.Next(1, 4))
                {
                    case 1:
                        rycerz = new Przeciwnik { Nazwa = "Upadły rycerz", Level = 15, HP = 300, Atak = 40, NagrodaXP = 75, NagrodaZloto = 15, Kolor = "bialy" };
                        break;
                    case 2:
                        rycerz = new Przeciwnik { Nazwa = "Rycerz Przysięgi", Level = 20, HP = 450, Atak = 60, NagrodaXP = 100, NagrodaZloto = 25, Kolor = "zielony" };
                        break;
                    default:
                        rycerz = new Przeciwnik { Nazwa = "Paladyn", Level = 25, HP = 750, Atak = 75, NagrodaXP = 150, NagrodaZloto = 40, Kolor = "czerwony" };
                        break;
                }

                PokazNaglowekWalki($"Nagle z gleby wygrzebuje się: {rycerz.Nazwa} (LVL: {rycerz.Level}, HP: {rycerz.HP})", rycerz.Kolor);

                string wynik = Walka(gracz, rycerz, ustawienia);

                if (wynik == "przegrana")
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nUmarłeś...");
                    Console.ResetColor();
                    Console.WriteLine("Może następnym razem się uda.");
                    return;
                }

                if (wynik == "wygrana")
                {
                    Console.WriteLine("\n========================================");
                    NagrodaZaWalke(gracz, rycerz.NagrodaXP, rycerz.NagrodaZloto);
                    gracz.ZabiteDowolneRycerze++;
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine($"Pokonałeś Rycerza! Zdobywasz {rycerz.NagrodaXP} XP oraz {rycerz.NagrodaZloto} złota.");
                    Console.ResetColor();

                    if (rycerz.Nazwa == "Upadły rycerz") gracz.ZabiciUpadliRycerze++;
                    else if (rycerz.Nazwa == "Rycerz Przysięgi") gracz.ZabiciRycerzePrzysiegi++;
                    else if (rycerz.Nazwa == "Paladyn") gracz.ZabiciPaladyni++;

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
                if (Console.ReadLine()?.Trim() == "2")
                {
                    Console.WriteLine("Opuszczasz teren opanowany przez martwych rycerzy i wracasz do HUBu.");
                    chec = false;
                }
            }
        }

        // =====================================================================
        //                    SPAWNER ZOMBIE (KASYNO Z ZOMBIE)
        // =====================================================================
        static void SpawnerZombie(bohater gracz)
        {
            Console.WriteLine("\nWchodzisz do Kasyna z Zombie. Neony migają, a między automatami snują się trupy...");

            var ustawienia = new UstawieniaWalki
            {
                UnikBazowy = 50,
                UnikZMikstura = 75,
                KaraZaPustaMiksture = true,
                MoznaZapisac = true,
                OpisAtaku = "Walisz z całej siły!"
            };

            bool chec = true;
            while (gracz.CzyZyje() && chec)
            {
                Przeciwnik zombie;
                switch (losuj.Next(1, 4))
                {
                    case 1:
                        zombie = new Przeciwnik { Nazwa = "Rezonator", Level = 77, HP = 1500, Atak = 180, NagrodaXP = 120, NagrodaZloto = 30, Kolor = "bialy" };
                        break;
                    case 2:
                        zombie = new Przeciwnik { Nazwa = "Zroślak", Level = 80, HP = 2200, Atak = 240, NagrodaXP = 160, NagrodaZloto = 45, Kolor = "zielony" };
                        break;
                    default:
                        zombie = new Przeciwnik { Nazwa = "Skoczek", Level = 83, HP = 1800, Atak = 300, NagrodaXP = 140, NagrodaZloto = 40, Kolor = "czerwony" };
                        break;
                }

                PokazNaglowekWalki($"Spomiędzy automatów wyłania się: {zombie.Nazwa} (LVL: {zombie.Level}, HP: {zombie.HP})", zombie.Kolor);

                string wynik = Walka(gracz, zombie, ustawienia);

                if (wynik == "przegrana")
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nUmarłeś...");
                    Console.ResetColor();
                    Console.WriteLine("Może następnym razem się uda.");
                    return;
                }

                if (wynik == "wygrana")
                {
                    Console.WriteLine("\n========================================");
                    NagrodaZaWalke(gracz, zombie.NagrodaXP, zombie.NagrodaZloto);
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine($"Pokonałeś Zombie! Zdobywasz {zombie.NagrodaXP} XP oraz {zombie.NagrodaZloto} złota.");
                    Console.ResetColor();

                    if (zombie.Nazwa == "Rezonator") gracz.ZabiciRezonatorzy++;
                    else if (zombie.Nazwa == "Zroślak") gracz.ZabiciZroslacy++;
                    else if (zombie.Nazwa == "Skoczek") gracz.ZabiciSkoczcy++;

                    if (gracz.AktywnyQuestDzordzo > 0 && !gracz.ZakonczonyQuestlineDzordzo)
                        Console.WriteLine($"Postęp zadania DZORDZO777: Rezonatorzy {gracz.ZabiciRezonatorzy} | Zroślacy {gracz.ZabiciZroslacy} | Skoczki {gracz.ZabiciSkoczcy}");

                    SprawdzAwans(gracz);
                    ZapisGry.Zapisz(gracz);
                    Console.WriteLine("========================================");
                }

                Console.WriteLine("\nCzy chcesz dalej walczyć?\t1. Tak | 2. Wróć do HUBu");
                if (Console.ReadLine()?.Trim() == "2")
                {
                    Console.WriteLine("Opuszczasz Kasyno z Zombie i wracasz do HUBu.");
                    chec = false;
                }
            }
        }

        // =====================================================================
        //                          QUESTLINE GREGA
        // =====================================================================
        static void rozmawiajZGriegiem(bohater gracz)
        {
            if (gracz.ZakonczonyQuestlineGrega)
            {
                PiszPowoli("GREG : Wykonałeś wszystkie moje zadania, nie mam już dla ciebie nic więcej. Powodzenia w lochach!");
                return;
            }

            switch (gracz.AktywnyQuestGrega)
            {
                case 0:
                    PiszPowoli("GREG : Witaj, młody! Potrzebuję kogoś do przetrzebienia ghouli. Pomożesz mi? | 1. Tak \t2. Nie");
                    string wybor = Console.ReadLine()?.Trim();

                    if (wybor == "1")
                    {
                        PiszPowoli("GREG : Świetnie! Zacznij od czegoś prostego, te słabe ghoule nie powinny sprawić ci kłopotu.");
                        PiszPowoli("Zadanie : Zabij 3 Słabe ghoule");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 20 złota i 30 XP");
                        Console.ResetColor();

                        gracz.AktywnyQuestGrega = 1;
                        gracz.NumerZadania = 1;
                        ResetujLiczniki(gracz);
                        ZapisGry.Zapisz(gracz);
                    }
                    else if (wybor == "2")
                    {
                        PiszPowoli("GREG : Rozumiem, wróć jak zmienisz zdanie.");
                    }
                    else
                    {
                        Console.WriteLine("Zły wybór.");
                    }
                    break;

                case 1:
                    if (gracz.ZabiteSlabeGhoule >= 3)
                    {
                        PiszPowoli("GREG : Dobra robota! Widzę, że masz talent do tej roboty.");
                        ZakonczQuestGrega(gracz, 20, 30, 2);

                        PiszPowoli("GREG : Teraz sprawdźmy, jak poradzisz sobie z każdym rodzajem ghoula.");
                        PiszPowoli("Zadanie : Zabij po 1 Słabym, Zwykłym i Silnym ghoulu");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 40 złota i 60 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"GREG : Jeszcze nie skończyłeś! Wróć, gdy ich zabijesz ({gracz.ZabiteSlabeGhoule}/3).");
                    }
                    break;

                case 2:
                    if (gracz.ZabiteSlabeGhoule >= 1 && gracz.ZabiteGhoule >= 1 && gracz.ZabiteSilneGhoule >= 1)
                    {
                        PiszPowoli("GREG : Całkiem nieźle! Znasz już wszystkie rodzaje ghouli.");
                        ZakonczQuestGrega(gracz, 40, 60, 3);

                        PiszPowoli("GREG : Ghouli przybywa, trzeba je przerzedzić. Tym razem więcej Silnych!");
                        PiszPowoli("Zadanie : Zabij 1 Słabego, 2 Zwykłe i 3 Silne ghoule");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 60 złota i 90 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"GREG : Jeszcze nie skończyłeś! (Słabe {gracz.ZabiteSlabeGhoule}/1 | Zwykłe {gracz.ZabiteGhoule}/1 | Silne {gracz.ZabiteSilneGhoule}/1).");
                    }
                    break;

                case 3:
                    if (gracz.ZabiteSlabeGhoule >= 1 && gracz.ZabiteGhoule >= 2 && gracz.ZabiteSilneGhoule >= 3)
                    {
                        PiszPowoli("GREG : Świetnie! Wioska jest ci wdzięczna.");
                        ZakonczQuestGrega(gracz, 60, 90, 4);

                        PiszPowoli("GREG : Słabeusze już nam nie zagrażają. Zajmij się prawdziwym zagrożeniem!");
                        PiszPowoli("Zadanie : Zabij 5 Zwykłych i 5 Silnych ghouli");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 100 złota i 150 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"GREG : Jeszcze nie skończyłeś! (Słabe {gracz.ZabiteSlabeGhoule}/1 | Zwykłe {gracz.ZabiteGhoule}/2 | Silne {gracz.ZabiteSilneGhoule}/3).");
                    }
                    break;

                case 4:
                    if (gracz.ZabiteGhoule >= 5 && gracz.ZabiteSilneGhoule >= 5)
                    {
                        PiszPowoli("GREG : Imponujące! Nie myślałem, że dasz radę.");
                        ZakonczQuestGrega(gracz, 100, 150, 5);

                        PiszPowoli("GREG : Ostatnie zadanie. Wyczyść teren z ghouli raz na zawsze!");
                        PiszPowoli("Zadanie : Zabij po 10 ghouli każdego rodzaju");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 200 złota i 300 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"GREG : Jeszcze nie skończyłeś! (Zwykłe {gracz.ZabiteGhoule}/5 | Silne {gracz.ZabiteSilneGhoule}/5).");
                    }
                    break;

                case 5:
                    if (gracz.ZabiteSlabeGhoule >= 10 && gracz.ZabiteGhoule >= 10 && gracz.ZabiteSilneGhoule >= 10)
                    {
                        PiszPowoli("GREG : Dokonałeś niemożliwego! Jesteś prawdziwym łowcą ghouli. To było moje ostatnie zadanie dla ciebie, dziękuję!");
                        ZakonczQuestGrega(gracz, 200, 300, 6);
                        gracz.ZakonczonyQuestlineGrega = true;
                        ZapisGry.Zapisz(gracz);
                    }
                    else
                    {
                        PiszPowoli($"GREG : Jeszcze nie skończyłeś! (Słabe {gracz.ZabiteSlabeGhoule}/10 | Zwykłe {gracz.ZabiteGhoule}/10 | Silne {gracz.ZabiteSilneGhoule}/10).");
                    }
                    break;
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
            gracz.NumerZadania = kolejnyQuest;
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
                PiszPowoli("WIEDŹMA : Jesteś jeszcze za słaby, dziecko. Wróć, gdy osiągniesz 15 poziom.");
                return;
            }

            if (gracz.ZakonczonyQuestlineWiedzmy)
            {
                PiszPowoli("WIEDŹMA : Dzięki tobie rycerze przestali mi przeszkadzać. Nie mam już dla ciebie zadań.");
                return;
            }

            switch (gracz.AktywnyQuestWiedzmy)
            {
                case 0:
                    PiszPowoli("WIEDŹMA : Martwi rycerze zakłócają moje rytuały. Pozbędziesz się ich dla mnie? | 1. Tak \t2. Nie");
                    string wybor = Console.ReadLine()?.Trim();

                    if (wybor == "1")
                    {
                        PiszPowoli("WIEDŹMA : Dobrze, dziecko. Zacznij od tych najsłabszych, Upadłych rycerzy.");
                        PiszPowoli("Zadanie : Zabij 5 Upadłych rycerzy");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 60 złota i 100 XP");
                        Console.ResetColor();

                        gracz.AktywnyQuestWiedzmy = 1;
                        ResetujLicznikiRycerzy(gracz);
                        ZapisGry.Zapisz(gracz);
                    }
                    else if (wybor == "2")
                    {
                        PiszPowoli("WIEDŹMA : Hmpf... wróć, gdy się odważysz.");
                    }
                    else
                    {
                        Console.WriteLine("Zły wybór.");
                    }
                    break;

                case 1:
                    if (gracz.ZabiciUpadliRycerze >= 5)
                    {
                        PiszPowoli("WIEDŹMA : Kocioł znów bulgocze spokojnie. Dobra robota.");
                        ZakonczQuestWiedzmy(gracz, 60, 100, 2);

                        PiszPowoli("WIEDŹMA : Teraz czas na silniejszych. Rycerze Przysięgi nie dają mi spać.");
                        PiszPowoli("Zadanie : Zabij 5 Rycerzy Przysięgi");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 90 złota i 150 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"WIEDŹMA : Jeszcze nie skończyłeś! ({gracz.ZabiciUpadliRycerze}/5 Upadłych rycerzy).");
                    }
                    break;

                case 2:
                    if (gracz.ZabiciRycerzePrzysiegi >= 5)
                    {
                        PiszPowoli("WIEDŹMA : Ich przysięgi zostały złamane na dobre. Czas na kolejny krok.");
                        ZakonczQuestWiedzmy(gracz, 90, 150, 3);

                        PiszPowoli("WIEDŹMA : Potrzebuję próbki od każdego rodzaju rycerza do mojego eliksiru.");
                        PiszPowoli("Zadanie : Zabij po 1 Upadłym rycerzu, Rycerzu Przysięgi i Paladynie");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 120 złota i 200 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"WIEDŹMA : Jeszcze nie skończyłeś! ({gracz.ZabiciRycerzePrzysiegi}/5 Rycerzy Przysięgi).");
                    }
                    break;

                case 3:
                    if (gracz.ZabiciUpadliRycerze >= 1 && gracz.ZabiciRycerzePrzysiegi >= 1 && gracz.ZabiciPaladyni >= 1)
                    {
                        PiszPowoli("WIEDŹMA : Idealnie, eliksir jest gotowy! Ale jeszcze nie koniec.");
                        ZakonczQuestWiedzmy(gracz, 120, 200, 4);
                        gracz.ZabiteDowolneRycerze = 0;
                        ZapisGry.Zapisz(gracz);

                        PiszPowoli("WIEDŹMA : Ostatnia prośba. Wytęp ich, ilu tylko zdołasz, aż zapadnie cisza!");
                        PiszPowoli("Zadanie : Zabij 20 dowolnych rycerzy");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 250 złota i 400 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"WIEDŹMA : Jeszcze nie skończyłeś! (Upadły {gracz.ZabiciUpadliRycerze}/1 | Przysięgi {gracz.ZabiciRycerzePrzysiegi}/1 | Paladyn {gracz.ZabiciPaladyni}/1).");
                    }
                    break;

                case 4:
                    if (gracz.ZabiteDowolneRycerze >= 20)
                    {
                        PiszPowoli("WIEDŹMA : Cisza... wreszcie cisza. Dziękuję ci, wojowniku. To było moje ostatnie zadanie dla ciebie.");
                        ZakonczQuestWiedzmy(gracz, 250, 400, 5);
                        gracz.ZakonczonyQuestlineWiedzmy = true;
                        ZapisGry.Zapisz(gracz);
                    }
                    else
                    {
                        PiszPowoli($"WIEDŹMA : Jeszcze nie skończyłeś! ({gracz.ZabiteDowolneRycerze}/20 dowolnych rycerzy).");
                    }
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
        //                       WYPISYWANIE POWOLI
        // =====================================================================
        static void PiszPowoli(string tekst, int opoznienieMs = 10)
        {
            foreach (char znak in tekst)
            {
                Console.Write(znak);
                Thread.Sleep(opoznienieMs);
            }
            Console.WriteLine();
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
                        Console.WriteLine("Nagroda: 150 złota i 100 XP");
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
                        ZakonczQuestDzordzo(gracz, 150, 100, 2);

                        PiszPowoli("DZORDZO777 : No kurwa tu jest jakiś spawner ja postoje tam w rogu i dopóki ich nie zabijesz poczekam wierze w ciebie.");
                        PiszPowoli("Zadanie : Zabij 5 zroślaków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 200 złota i 150 XP");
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
                        PiszPowoli("DZORDZO777 : O KURWA SIADŁY TRZY SIÓDEMKI W LINII! Bębny kręcą jak pojebane!");
                        ZakonczQuestDzordzo(gracz, 200, 150, 3);

                        PiszPowoli("DZORDZO777 : Mordeczko wrzucam kolejną stówkę do maszyny, ale jakieś Skoczki skaczą po przyciskach! Zdejmij 5 sztuk bo nie mogę kliknąć SPIN!");
                        PiszPowoli("Zadanie : Zabij 5 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 250 złota i 200 XP");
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
                        PiszPowoli("DZORDZO777 : Pięknie automatowiczu! Wjechały darmowe spiny, maszyna aż podskakuje!");
                        ZakonczQuestDzordzo(gracz, 250, 200, 4);

                        PiszPowoli("DZORDZO777 : Teraz podbijamy stawkę na max bet! Zrobiła się zadyma, zajeb po 3 z każdego rodzaju bo mi zasłaniają ekran!");
                        PiszPowoli("Zadanie : Zabij 3 Rezonatorów, 3 Zroślaków i 3 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 300 złota i 250 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć ({gracz.ZabiciSkoczcy}/5).");
                    }
                    break;

                case 4:
                    if (gracz.ZabiciSkoczcy >= 3 && gracz.ZabiciZroslacy >= 3 && gracz.ZabiciRezonatorzy >= 3)
                    {
                        PiszPowoli("DZORDZO777 : Zajebiście to lecimy dalej nakurwiamy vixe na tych bębnach!");
                        ZakonczQuestDzordzo(gracz, 300, 250, 5);

                        PiszPowoli("DZORDZO777 : Słuchaj automatowiczu, wpadł mnożnik x10! Następne zadanie to zajebanie 10 zroślaków i 10 rezonatorów żebym mógł dalej kręcić.");
                        PiszPowoli("Zadanie : Zabij 10 Rezonatorów i 10 Zroślaków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 375 złota i 300 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć (Rezonatorzy: {gracz.ZabiciRezonatorzy}/3, Zroślacy: {gracz.ZabiciZroslacy}/3, Skoczki: {gracz.ZabiciSkoczcy}/3).");
                    }
                    break;

                case 5:
                    if (gracz.ZabiciRezonatorzy >= 10 && gracz.ZabiciZroslacy >= 10)
                    {
                        PiszPowoli("DZORDZO777 : Ale sieczka! Automat aż iskrzy od tych 777, żetony sypią się na podłogę!");
                        ZakonczQuestDzordzo(gracz, 375, 300, 6);

                        PiszPowoli("DZORDZO777 : Kurwa te skaczące pokraki chcą mi zajebać wygraną z podajnika! Rozwal 15 Skoczków!");
                        PiszPowoli("Zadanie : Zabij 15 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 450 złota i 350 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć (Rezonatorzy: {gracz.ZabiciRezonatorzy}/10, Zroślacy: {gracz.ZabiciZroslacy}/10).");
                    }
                    break;

                case 6:
                    if (gracz.ZabiciSkoczcy >= 15)
                    {
                        PiszPowoli("DZORDZO777 : No i elegancko mordeczko! Patrz jakie linie lecą, wtorek oddaje jak złoto!");
                        ZakonczQuestDzordzo(gracz, 450, 350, 7);

                        PiszPowoli("DZORDZO777 : Idziemy na automaty dla grubych ryb! Wyczyść 12 Zroślaków i 12 Skoczków, bo stoją przy najlepszej maszynie!");
                        PiszPowoli("Zadanie : Zabij 12 Zroślaków i 12 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 525 złota i 425 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć ({gracz.ZabiciSkoczcy}/15).");
                    }
                    break;

                case 7:
                    if (gracz.ZabiciZroslacy >= 12 && gracz.ZabiciSkoczcy >= 12)
                    {
                        PiszPowoli("DZORDZO777 : O KURWA WJECHAŁ BONUS ROUND! Cały ekran w wildach, trzymaj mnie!");
                        ZakonczQuestDzordzo(gracz, 525, 425, 8);

                        PiszPowoli("DZORDZO777 : Teraz prawdziwy test automatowicza przed wejściem na VIPy! Rozjeb po 7 z każdego rodzaju!");
                        PiszPowoli("Zadanie : Zabij 7 Rezonatorów, 7 Zroślaków i 7 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 600 złota i 500 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć (Zroślacy: {gracz.ZabiciZroslacy}/12, Skoczki: {gracz.ZabiciSkoczcy}/12).");
                    }
                    break;

                case 8:
                    if (gracz.ZabiciRezonatorzy >= 7 && gracz.ZabiciZroslacy >= 7 && gracz.ZabiciSkoczcy >= 7)
                    {
                        PiszPowoli("DZORDZO777 : Jesteś jebany król hazardu! Wbijamy na strefę VIP kręcić za grube banknoty!");
                        ZakonczQuestDzordzo(gracz, 600, 500, 9);

                        PiszPowoli("DZORDZO777 : Wrzucam tysiaka do maszyny! Zrób mi tu spokój, rozwal 15 Rezonatorów i 15 Skoczków!");
                        PiszPowoli("Zadanie : Zabij 15 Rezonatorów i 15 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 700 złota i 600 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć (Rezonatorzy: {gracz.ZabiciRezonatorzy}/7, Zroślacy: {gracz.ZabiciZroslacy}/7, Skoczki: {gracz.ZabiciSkoczcy}/7).");
                    }
                    break;

                case 9:
                    if (gracz.ZabiciRezonatorzy >= 15 && gracz.ZabiciSkoczcy >= 15)
                    {
                        PiszPowoli("DZORDZO777 : SUPER BIG WIN SIADŁ! Dzwonią dzwonki w całym kasynie, jedziemy dalej!");
                        ZakonczQuestDzordzo(gracz, 700, 600, 10);

                        PiszPowoli("DZORDZO777 : Słuchaj automatowiczu, teraz totalny all-in! Zdejmij po 12 z każdego rodzaju!");
                        PiszPowoli("Zadanie : Zabij 12 Rezonatorów, 12 Zroślaków i 12 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 777 złota i 700 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć (Rezonatorzy: {gracz.ZabiciRezonatorzy}/15, Skoczki: {gracz.ZabiciSkoczcy}/15).");
                    }
                    break;

                case 10:
                    if (gracz.ZabiciRezonatorzy >= 12 && gracz.ZabiciZroslacy >= 12 && gracz.ZabiciSkoczcy >= 12)
                    {
                        PiszPowoli("DZORDZO777 : MEGA JACKPOT JUŻ ŚWIECI NA TABLICY! Jeszcze jeden obrót i rozbijamy ten lokal!");
                        ZakonczQuestDzordzo(gracz, 777, 700, 11);

                        PiszPowoli("DZORDZO777 : Przed złotym automatem stoi ostatnia fala ścierwa! Wyczyść po 15 z każdego rodzaju!");
                        PiszPowoli("Zadanie : Zabij 15 Rezonatorów, 15 Zroślaków i 15 Skoczków");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 850 złota i 800 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć (Rezonatorzy: {gracz.ZabiciRezonatorzy}/12, Zroślacy: {gracz.ZabiciZroslacy}/12, Skoczki: {gracz.ZabiciSkoczcy}/12).");
                    }
                    break;

                case 11:
                    if (gracz.ZabiciRezonatorzy >= 15 && gracz.ZabiciZroslacy >= 15 && gracz.ZabiciSkoczcy >= 15)
                    {
                        PiszPowoli("DZORDZO777 : KURWA CO ZA RZEŹ! Ale patrz kto siedzi przy złotym jednorękim bandycie – to sam Boss Kasyna!");
                        ZakonczQuestDzordzo(gracz, 850, 800, 12);

                        PiszPowoli("DZORDZO777 : Mordeczko gramy o pełną pulę, cały wtorek na to czekaliśmy! Rozpierdol Bossa Kasyna i kręcimy finałowego spina!");
                        PiszPowoli("Zadanie : Pokonaj Ogromny Automat (Boss Kasyna)");
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine("Nagroda: 1000 złota i 1000 XP");
                        Console.ResetColor();
                    }
                    else
                    {
                        PiszPowoli($"DZORDZO777 : KURWA! Zabij ich i dopiero wróć (Rezonatorzy: {gracz.ZabiciRezonatorzy}/15, Zroślacy: {gracz.ZabiciZroslacy}/15, Skoczki: {gracz.ZabiciSkoczcy}/15).");
                    }
                    break;

                case 12:
                    if (gracz.ZabityBossKasyna)
                    {
                        PiszPowoli("DZORDZO777 : JEST KURWA! MEGA ULTRA GRAND JACKPOT! 777 SIADŁO NA KAŻDEJ LINII! Dzięki automatowiczu, to był najlepszy wtorek w życiu!");
                        ZakonczQuestDzordzo(gracz, 1000, 1000, 13);
                        gracz.ZakonczonyQuestlineDzordzo = true;
                        ZapisGry.Zapisz(gracz);
                    }
                    else
                    {
                        PiszPowoli("DZORDZO777 : KURWA! Boss Kasyna dalej trzyma łapę na złotej maszynie, idź go rozwal i wracaj kręcić!");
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
                    Console.WriteLine("3. CELE GRY: Od 10 LVL możesz wyzwać BOSSa (BERU), a od 15 LVL odwiedź Chatkę Wiedźmy w Dzielnicy Sklepowej.");
                    Console.WriteLine("4. EKWIPUNEK: Wpisz E (w HUBie lub w walce), aby zobaczyć założony sprzęt.");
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
