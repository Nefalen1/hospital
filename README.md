create table paciente(
cpf varchar(20) primary key,
nome varchar (100) not null,
data_nascimento date not null,
telefone varchar(20)
);


create table medico(
id_medico int primary key,
nome varchar(100) not null,
especialidades varchar(20) not null
);

create table consultas(
id_consulta int primary key,
data_consulta varchar(100)not null,
diagnostico varchar(200),
cpf_paciente varchar(20) not null,
id_medico int not null,


constraint fk_paciente
foreign key(cpf_paciente)
references paciente(cpf),

constraint fk_medico
foreign key(id_medico)
references medico(id_medico)
);
