Welcome to the sc202210u1e1-SamuelElHG wiki!

            //debemos llenar los pixeles de 16384 al 24576,
            //Si presionamos la F, esos espacios se vuelven -1
            //Si presionamos la C, los espacios se vuelve 0

            int PixelesALlenar = 0;
            string TeclaPulsada;
            int contadorPixeles = 16384;
            bool SeguirElCiclo = false;
            while (SeguirElCiclo == false)   //Este While es para que el ciclo sea infinito, y que siempre vuelva al principio, pedir la tecla y comenzar el llenado, equivalente al 0;JMP al final del código de bajo nivel
            {
                TeclaPulsada = Console.ReadLine();  //el input de tecla

                if (TeclaPulsada == "F" | TeclaPulsada == "f")  //si el input es F, los píxeles se deben llenar, para eso el valor de memoria de la ram debe ser -1. Este es el comparativo del input, el equivalente a comparar el espacio último de memoria con uno de los primeros, donde está guardado el valor de C o de F
                {
                    while (contadorPixeles < 24576)  //se repetirá hasta que lleguen al último valor de memoria
                    {
                        PixelesALlenar = -1;
                        contadorPixeles++;   //leva la cuenta de qué pixel se llena, así como en el ensamblador tengo un contador que va subiendo, para compararse con el valor máximo de 24576
                    }
                }
                contadorPixeles = 0; //se reinicia el contador de píxeles a 0


                if (TeclaPulsada == "C" | TeclaPulsada == "c") //si el input es C, los píxeles se vacían, por lo que el valor de memoria debe ser 0. Este es el comparativo del input, el equivalente a comparar el espacio último de memoria con uno de los primeros, donde está guardado el valor de C o de F
                {  
                    while (contadorPixeles < 24576) //se repetirá hasta que lleguen al último valor de memoria
                    {
                        PixelesALlenar = 0;
                        contadorPixeles++;  //leva la cuenta de qué pixel se llena
                    }
                }
                contadorPixeles = 0;
            
