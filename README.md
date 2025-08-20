CREATE TABLE Funcionario (ID serial primary key, nome text, salario numeric (10,2));


CREATE TABLE Funcionario_log (ID serial primary key,id_funcionario int, novo_salario numeric (10,2),   antigo_salario NUMERIC(10,2),
 data_alteracao TIMESTAMPTZ NOT NULL DEFAULT now());

insert into Funcionario (nome, salario)
values ('saldanha', 1000)
	   ,('maria', 10000)
	   ,('jorge', 5000),
	   ('tiago',1000)
	   
	   
CREATE TABLE Func_email (ID serial primary key, id_funcionario int, nome_func text, data_inclusao TIMESTAMPTZ NOT NULL DEFAULT now(), enviado boolean NOT NULL DEFAULT false);

select * from funcionario

select * from funcionario_log
delete from funcionario WHERE ID = 1; 

CREATE OR REPLACE FUNCTION f_log_func() 
RETURNS TRIGGER AS $$ 
BEGIN 

  IF new.salario>2*old.salario THEN
  
  RAISE EXCEPTION 'Novo salario não pode ser alterado' ;
  
INSERT INTO Func_email(id_funcionario, novo_salario, data_alteracao, antigo_salario) 
VALUES (new.id, new.salario, now(), old.salario); 
  
RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 



CREATE OR REPLACE FUNCTION f_log_email() 
RETURNS TRIGGER AS $$
BEGIN 
  RAISE NOTICE 'Novo funcionário cadastrado';

  INSERT INTO Func_email (id_funcionario,nome_func,data_inclusao,enviado ) VALUES (
    NEW.id,
    NEW.nome,
    NOW(),
    FALSE
  );

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER g_logfunc
AFTER UPDATE
ON Funcionario
FOR EACH ROW
WHEN (old.salario<>new.salario)
EXECUTE FUNCTION f_log_func();


CREATE TRIGGER trg_log_email
AFTER INSERT ON Funcionario
FOR EACH ROW

EXECUTE FUNCTION  f_log_email();

update Funcionario set salario = 6000 where id = 1

select fl.id, f.nome, fl.novo_salario, fl.data_alteracao
from funcionario_log fl inner join funcionario f on (f.id = fl.id_funcionario)

alter table Funcionario_log add column antigo_salario numeric


CREATE OR REPLACE FUNCTION f_delete_func()
RETURNS TRIGGER AS $$
BEGIN
  IF EXISTS (SELECT 1 FROM Funcionario_log WHERE id_funcionario = OLD.id) THEN
    RAISE EXCEPTION 'Funcionário não pode ser excluído';
  END IF;

  RETURN OLD;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER trg_prevent_delete
BEFORE DELETE ON Funcionario
FOR EACH ROW
EXECUTE FUNCTION f_delete_func();
