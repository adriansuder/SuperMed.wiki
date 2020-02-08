# Krótki opis tabel bazy danych 
W bazie danych przechowujemy niezbędne informacje do prawidłowego działania aplikacji.
W tabelach AspNet przechowywane są informację na temat kont użytkowników.
Tabele Doctors/Patients przechowują szczegółowe informację na temat konkretnych użytkowników doktorów lub pacjentów, są one powiązane z tabelą AspNetUsers w relacji 1 do 1, zatem jeden użytkownik może być wyłącznie pacjentem lub doktorem.
Tabela Appointments służy do przechowywania danych na temat umówionych wizyt, a tabela DoctorAbsences przechowuje dni wolne dodawane przez lekarzy.
# Diagram bazy danych 
[[images/1.jpg]]
