<a href="https://ibb.co/RzBWDcZ"><img src="https://i.ibb.co/pJRpLdG/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'></a><br />
<br/>
<a href="https://ibb.co/PY2cCtY"><img src="https://i.ibb.co/pPHfXnP/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'></a><br />
<br/>
<a href="https://ibb.co/ncYdMcs"><img src="https://i.ibb.co/2tCV3t7/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'></a><br />
<br/>
<a href="https://ibb.co/jZMYCnW"><img src="https://i.ibb.co/3YNbxgM/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'></a><br />
<br/>
<a href="https://ibb.co/w6QXj8x"><img src="https://i.ibb.co/kcDfvzW/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'></a><br />
<br/>
<a href="https://ibb.co/jg086wX"><img src="https://i.ibb.co/gzqrjWK/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://es.imgbb.com/'></a><br />
<br/>
<h1>SCRIPT <h1/>
<p>  
 ***REGISTRO USUARIO ***

Create table Registro_usuario(
IdCedula int not null,
Nombre varchar (40) not null,
Apellido varchar (40) not null,
Usuario varchar (40) not null,
Contraseña float (8) not null,
Estrato int (1) not null,
Primary key (IdCedula)
)
  <p/>
 <br/>

<p>  
***EELECTRODOMÉSTICO***


*EELECTRODOMÉSTICO*

Create table electrodomestico ( IdElectrodomestico int not null, Codigo int not null, Nombre varchar (60) not null, Primary key (IdElectrodomestico) )ALTER TABLE electrodomestico ADD COLUMN Usuario int not null UNIQUE; ALTER TABLE electrodomestico ADD constraint Usuario  foreign key (Usuario) references Registro_usuario(Usuario)
<p/>

<br/>
<p>  
***ESTRATO***

create table Estrato ( IdCodigoe int not null, Nombre varchar (40) not null, primary key (IdCodigoe), IdCedula int not null, ) ALTER TABLE Estrato ADD COLUMN Usuario int not null UNIQUE; ALTER TABLE Estrato ADD constraint Usuario FKC foreign key (Usuario) references Registro_usuario(Usuario)


<p/>

<br/>
<p>  
*** COSTO POR ESTRATO***

* COSTO POR ESTRATO*

create table costo_Estrato ( IdCestrato int not null, Estrato varchar (10) not null, Costo int not null, primary key (Idestrato) IdEstrato int not null ) ALTER TABLE costo_Estrato ADD COLUMN Nombre int not null UNIQUE; ALTER TABLE costo_Estrato ADD constraint Nombre FKIE foreign key (Nombre) references Estrato (Nombre)


<p/>

<br/>
<p>  
***ES COSTO MENSUAL***


create table costo_Mensual (
IdcostoM int not null,
Electrodomestico varchar (100) not null,
Cantidad int not null,
Potencia varchar (20) not null,
Horas_uso int not null,
Consumo_diario int not null,
Consumo_mensual int not null,
Primary key (IdcostoM),
IdElectrodomestico int not null,
)
 ALTER TABLE costo_Mensual ADD  constraint IdElectrodomestico  FKED foreign key (IdElectrodomestico)
references electrodomestico(IdElectrodomestico)


<p/>



