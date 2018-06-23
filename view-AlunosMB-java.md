package view;

import com.google.gson.Gson;
import com.google.gson.reflect.TypeToken;
import com.sun.jersey.api.client.Client;
import com.sun.jersey.api.client.WebResource;
import java.util.List;

import javax.faces.bean.ManagedBean;

import model.Aluno;

@ManagedBean
public class AlunosMB {

    public List<Aluno> getAlunosMatriculados() { //sol
        Client cli = Client.create();          //tirei new           
        WebResource webRes = 
        cli.resource("http://localhost:8080/FBE_Aula2_1/webresources/alunos");
      //  return webRes.get(String.class);
        
        String json = webRes.get(String.class);
        Gson gson = new Gson();
        return gson.fromJson(json,new TypeToken<List<Aluno>>(){}.getType()); //tirei getClass
        //fromjson converte a partoir de json oara un certo
        //typetoken converte para un tipo no
    }  


    
}
