Welcome to the flutter wiki!

MAIN:
import 'package:ejemploexame/primer_ejercicio.dart';
import 'package:ejemploexame/provider_ejemplo.dart';
import 'package:ejemploexame/segundo_ejercicio.dart';
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(const MisProviders());
}

class MisProviders extends StatelessWidget {
  const MisProviders({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MultiProvider(
        providers: [
          ChangeNotifierProvider(create: (_) => ProviderEjemplo())
        ],
        child: MiMaterialApp(),
    );
  }
}
class MiMaterialApp extends StatelessWidget {
  const MiMaterialApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      initialRoute: 'primero',
      routes: {
        'primero' : ( _ ) => PrimerEjercicio(),
        'segundo' : ( _ ) => SegundoEjercicio()
      },
    );
  }
}



Primer ejercicio:

import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

import 'provider_ejemplo.dart';

class PrimerEjercicio extends StatelessWidget {
  const PrimerEjercicio({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
        appBar: AppBar(
          title: Text('Primer Ejercicio'),
          actions: [
            _getTextButton(0),
            SizedBox(width: 10,),
            _getTextButton(1)
          ],
        ),
        body: Column(
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            Row(
              children: [
                  MiIconButton(indice: 0),
                  MiIconButton(indice: 1)
              ],
            ),
            MiContenedor(tamInicial: 50)
          ],
        )

    );
  }
  Widget _getTextButton(int indice){
    return Consumer(builder: (BuildContext context, ProviderEjemplo provider, Widget? child) {
      return Text('${provider.numClicks[indice]}');
    },);

  }
}

class MiContenedor extends StatefulWidget {
  final double tamInicial;
  const MiContenedor({Key? key, required this.tamInicial}) : super(key: key);

  @override
  State<MiContenedor> createState() => _MiContenedorState();
}

class _MiContenedorState extends State<MiContenedor> {
  @override
  Widget build(BuildContext context) {
    
    ProviderEjemplo providerEjemplo = Provider.of<ProviderEjemplo>(context,listen: true);
    if (providerEjemplo.size==0) providerEjemplo.size = widget.tamInicial;

    return InkWell(
      onDoubleTap: () => Navigator.of(context).pushNamed('segundo',arguments: providerEjemplo.size),
      child: Container(
        width: providerEjemplo.size,
        height: providerEjemplo.size,
        color: Colors.green,
      ),
    );
  }
}


class MiIconButton extends StatefulWidget {
  final int indice;

  const MiIconButton({Key? key, required this.indice}) : super(key: key);

  @override
  State<MiIconButton> createState() => _MiIconButtonState();
}

class _MiIconButtonState extends State<MiIconButton> {
  bool pulsado = false;

  @override
  Widget build(BuildContext context) {
    ProviderEjemplo provider = Provider.of<ProviderEjemplo>(context,listen: false);

    return IconButton(
        onPressed: () {
          var incremento = 0.0;
          if (widget.indice==0) incremento = 20;
          else incremento = -20;

          provider.pulsarClick(widget.indice,incremento);

          setState(() {
            pulsado = !pulsado;
          });
        },
        icon: pulsado ? Icon(Icons.map) : Icon(Icons.camera)
    );
  }
}


Provider:

import 'package:flutter/material.dart';

class ProviderEjemplo with ChangeNotifier
{
  List<String>_datos = ['Angel','Ana','Luisa'];

  double size=0;
  List<int>numClicks = [0,0];

  List<String> getDatos(){
    return _datos;
  }

  void removeDato(String dato){
    _datos.remove(dato);
    notifyListeners();
  }


  void pulsarClick(int indice,double incTamanho){
    numClicks[indice] +=1;
    size += incTamanho;
    print(size);
    if(size<0) size = 0;
    notifyListeners();
  }

}

Segundo ejercicio:
import 'package:ejemploexame/provider_ejemplo.dart';
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

class SegundoEjercicio extends StatelessWidget {
  const SegundoEjercicio({Key? key}) : super(key: key);



  @override
  Widget build(BuildContext context) {
    final size = ModalRoute.of(context)!.settings.arguments as double;

    final ProviderEjemplo providerEjemplo = Provider.of<ProviderEjemplo>(context,listen: true);

    return Scaffold(
        appBar: AppBar(
          title: Text('Segundo Ejercicio:$size'),
        ),
        body: ListView(
          children: providerEjemplo.getDatos().map((e) => _ElementoLista(dato: e)).toList(),
        )
    );
  }
}

class _ElementoLista extends StatelessWidget {
  final String dato;
  const _ElementoLista({Key? key, required this.dato}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    final ProviderEjemplo provider = Provider.of<ProviderEjemplo>(context,listen: false); // Non fai falla true xa que ao eliminar o elemento da lista se redibuxa toda

    return  GestureDetector(
      onTap: () => Navigator.of(context).pop(),
      onDoubleTap: () => provider.removeDato(dato),
      child: Container(
        height: 50,
        width: double.infinity,
        color: Colors.red,child:
        Text('${dato}',textAlign: TextAlign.center,),
      ),
    );
  }

}
 


