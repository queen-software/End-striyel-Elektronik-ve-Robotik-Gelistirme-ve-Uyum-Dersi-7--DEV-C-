# End-striyel-Elektronik-ve-Robotik-Gelistirme-ve-Uyum-Dersi-7--DEV-C-

## asal sayı bulma

    #include <iostream>
    using namespace std;
    
    int main() {
        int low = 1, high = 500;   // Başlangıç ve bitiş değerleri
        int i;
        bool is_prime = true;
    
        cout << "Prime numbers between " << low << " and " << high << " are:" << endl;
    
        while (low < high) {
            is_prime = true;
    
            // 0 ve 1 asal değil
            if (low == 0 || low == 1) {
                is_prime = false;
            }
    
            // low sayısını bölen var mı diye kontrol et
            for (i = 2; i <= low / 2; ++i) {
                if (low % i == 0) {
                    is_prime = false;
                    break;
                }
            }
    
            // eğer asal kaldıysa ekrana yazdır
            if (is_prime)
                cout << low << " ";
    
            ++low; // sıradaki sayıya geç
        }
    
        cout << endl;
        return 0;
    }
### PALİNDROM MU?

      #include <iostream>
      #include<string>
      using namespace std;
      
      int main() {
      
          string metin;
          cout << "Bir kelime veya sayi girin: ";
          cin >> metin;
      
          bool palindromMu = true;
          int uzunluk = metin.length();
      
          for (int i = 0; i < uzunluk / 2; i++) {
              if (metin[i] != metin[uzunluk - 1 - i]) {
                  palindromMu = false;
                  break;
              }
          }
      
          if (palindromMu)
              cout << metin << " bir palindromdur." << endl;
          else
              cout << metin << " bir palindrom degildir." << endl;
      
          return 0;
      }


### Harf mi sayı mı yoksa noktalama mı 

    
    #include <iostream>
    
    #include <string>
    using namespace std;
    
    int main() {
        string giris;
    
        while (true) {
            cout << "Bir kelime veya sayi girin (Cikmak icin q): ";
            cin >> giris;
    
            if (giris == "q" || giris == "Q") {
                cout << "Program sonlandirildi." << endl;
                break;
            }
    
            
            for (int i = 0; i < giris.length(); i++) {
                char ch = giris[i];
                cout << "Girdiginiz karakter: " << ch << " --> ";
    
                if (isalpha(ch)) {
                    cout << "Harf" << endl;
                }
                else if (isdigit(ch)) {
                    cout << "Rakam" << endl;
                }
                else if (ispunct(ch)) {
                    cout << "Noktalama isareti" << endl;
                }
                else {
                    cout << "Baska bir karakter" << endl;
                }
            }
        }
    
        return 0;
    }
  ## C++ Structures 

  #include <iostream>
#include <string>
using namespace std;

struct Ogrenci{
	string ad;
	string soyad;
	int age;
	string sinif;
	
	
};
void ekrana_yazdir(Ogrenci ogrenci){

   cout<<" adi: "<< ogrenci.ad<<" soyadi: "<< ogrenci.soyad<<" sinif: "<< ogrenci.sinif<<" yas: "<< ogrenci.age<<endl;
}
int main(int argc,char** argv) {


//1.Yöntem	
Ogrenci ogrenci1;
ogrenci1.ad ="QUEEN";
ogrenci1.soyad="Software";
ogrenci1.sinif="web programlama";
ogrenci1.age =27;
cout<<"Ogrenci adı:"<<ogrenci1.ad<<" Soyad"<<ogrenci1.soyad<<" Sinif : "<<ogrenci1.sinif<<"Yaş"<<ogrenci1.age <<endl;






//2.yöntem
Ogrenci ogrenci2 ={"Ceyda","Alti ",25,"Prof.Dr. Makine Muhendisi"};
ekrana_yazdir(ogrenci1);
ekrana_yazdir(ogrenci2);
}







/*	


string	ogrenci_adlari[] = {"Buse","Omer","Burak",}
*/

--------------------------------------------------------------------------------------------
    #include <iostream>
    #include <string>
    #include <vector>
    using namespace std;
    
    struct Ogrenci{
    	string ad;
    	string soyad;
    	int age;
    	string sinif;
    	
    	
    };
    /*
    void ekrana_yazdir(Ogrenci ogrenci){
    
       cout<<" adi: "<< ogrenci.ad<<" soyadi: "<< ogrenci.soyad<<" sinif: "<< ogrenci.sinif<<" yas: "<< ogrenci.age<<endl;
    }
    int main(int argc,char** argv) {
    
    
    //1.Yöntem	
    Ogrenci ogrenci1;
    ogrenci1.ad ="QUEEN";
    ogrenci1.soyad="Software";
    ogrenci1.sinif="web programlama";
    ogrenci1.age =27;
    cout<<"Ogrenci adı:"<<ogrenci1.ad<<" Soyad"<<ogrenci1.soyad<<" Sinif : "<<ogrenci1.sinif<<"Yaş"<<ogrenci1.age <<endl;
    
    
    
    
    
    
    //2.yöntem
    Ogrenci ogrenci2 ={"Ceyda","Alti ",25,"Prof.Dr. Makine Muhendisi"};
    ekrana_yazdir(ogrenci1);
    ekrana_yazdir(ogrenci2);
    }
    
    */
    
    
    //kullanıcıdan kaç adet öğrenci girilecek bilgisi al ve öğrenci ekran çıktısı olarak öğrenci listesini gösteriniz
    
    int main(int argc,char** argv) {
    
    
    
    int adet ;
    cout<<"Kaç ogrenci gireceksiniz."<<endl;
    cin>>adet;
    vector<Ogrenci> ogrenciler;
    
    
    for (int i =1; i<=adet;i++){
    	string name, surname,lesson;
    	int age ;
    	cout<<i<<" . Ogrencinin adi : "<<endl;
    	cin>>name;
    		cout<<i<<" . Ogrencinin soyadi : "<<endl;
    	cin>>surname;
    		cout<<i<<" . Ogrencinin sinifi : "<<endl;
    	cin>>surname;
    	cout<<i<<" . Ogrencinin yas : "<<endl;
    	cin>>age;
    	Ogrenci student = {name,surname,age,lesson	};
    	ogrenciler.push_back(student);
    	
        }
       /* for (int i= 0;i<adet; i++){
        	cout<<"Ogrenci adı:"<<ogrenciler[i].ad<<" Soyad"<<ogrenciler[i].soyad<<" Sinif : "<<ogrenciler[i].sinif<<"Yaş"<<ogrenciler[i].age <<endl;
    	}*/
    
    	
    
    }
    
    /*	
    
    
    string	ogrenci_adlari[] = {"Buse","Omer","Burak",}
    */


          
