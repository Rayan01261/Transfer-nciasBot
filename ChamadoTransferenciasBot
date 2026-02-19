

from selenium import webdriver
from selenium.webdriver.support.ui import Select

from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.chrome.options import Options

from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support import expected_conditions as EC
from bs4 import BeautifulSoup

import time
import os
import requests
import urllib.parse
import os
import re
import shutil
import threading
import queue
from pathlib import Path
from PyPDF2 import PdfReader

import os
os.environ["HTTPS_PROXY"] = "PROXY DA REDE"  

fila_de_updates = queue.Queue()

def renomear_e_mover_pdf(chamado_numero):



    downloads = Path.home() / "Downloads"


    destino = r"DESTINO DA TRANSFERENCIA"


    pdfs = list(downloads.glob("*.pdf"))

    if not pdfs:
        raise Exception("Nenhum PDF encontrado na pasta Downloads.")


    pdf_mais_recente = max(pdfs, key=os.path.getmtime)

    print(f"PDF encontrado: {pdf_mais_recente.name}")


    reader = PdfReader(pdf_mais_recente)

    texto_completo = ""

    for pagina in reader.pages:
        texto_completo += pagina.extract_text() + "\n"


    padrao_grp = r"Número\s*-\s*(\d+)"

    match = re.search(padrao_grp, texto_completo)

    if not match:
        raise Exception("Número da GRP não encontrado no PDF.")

    numero_grp = match.group(1)

    print(f"GRP encontrada: {numero_grp}")


    novo_nome = f"{chamado_numero}_{numero_grp}.pdf"

    caminho_destino = os.path.join(destino, novo_nome)


    shutil.move(str(pdf_mais_recente), caminho_destino)

    print("Arquivo salvo em:")
    
    print(caminho_destino)

    return caminho_destino


def renomear_e_mover_pdf_em_massa(chamado_numero):



    downloads = Path.home() / "Downloads"


    destino = r"DESTINO"

    pdfs = list(downloads.glob("*.pdf"))

    if not pdfs:
        raise Exception("Nenhum PDF encontrado na pasta Downloads.")

    pdf_mais_recente = max(pdfs, key=os.path.getmtime)

    print(f"PDF encontrado: {pdf_mais_recente.name}")

    reader = PdfReader(pdf_mais_recente)

    texto_completo = ""

    for pagina in reader.pages:
        texto_completo += pagina.extract_text() + "\n"

    padrao_grp = r"Número\s*-\s*(\d+)"

    match = re.search(padrao_grp, texto_completo)

    if not match:
        raise Exception("Número da GRP não encontrado no PDF.")

    numero_grp = match.group(1)

    print(f"GRP encontrada: {numero_grp}")


    novo_nome = f"{chamado_numero}_{numero_grp}.pdf"

    caminho_destino = os.path.join(destino, novo_nome)

    shutil.move(str(pdf_mais_recente), caminho_destino)

    print("Arquivo salvo em:")
    enviar_telegram("GRP salvo na pasta correta.")
    print(caminho_destino)

    return caminho_destino



# ================= CONFIG =================

ARQUIVO_UPDATE = "ultimo_update_transferencia.txt"
ARQUIVO_ENTRADA = "patrimonios.txt"
ARQUIVO_SAIDA = "resultado.txt"
ultimo_update = 0

chat_id = "ID DO CHAT"
token = "TOKEN DO BOT"
URL = f"https://api.telegram.org/bot{token}"

INTERVALO = 10  


# ================= CARREGA ULTIMO UPDATE =================

if os.path.exists(ARQUIVO_UPDATE):
    try:
        with open(ARQUIVO_UPDATE) as f:
            ultimo_update = int(f.read().strip())
    except:
        ultimo_update = 0


# ================= SELENIUM =================

options = Options()
#options.add_argument("--headless=new")  # Ative se quiser rodar invisível
options.add_argument("--no-sandbox")
options.add_argument("--disable-dev-shm-usage")
options.add_argument("--disable-gpu")
options.add_argument("--window-size=1920,1080")



    
    
    
# ================= TELEGRAM =================

def enviar_telegram(msg):

    url = f"https://api.telegram.org/bot{token}/sendMessage"

    params = {
        "chat_id": chat_id,
        "text": msg,
        "parse_mode": "HTML"
    }

    try:
        requests.get(url, params=params, timeout=10)
    except:
        pass


def salvar_ultimo_update(id_update):
    with open(ARQUIVO_UPDATE, "w") as f:
        f.write(str(id_update))


def transferiresp(objeto,destino,chamado,driver,wait):
    print("Consultando objeto")
    enviar_telegram("Iniciando transferência...")
    origem = consulta(objeto,driver,wait,True)



    if(origem == "inexistente"):
        enviar_telegram("O Objeto não foi encontrado.")
        return

    botao = wait.until(
        EC.element_to_be_clickable((
            By.XPATH, 
            "//span[text()='Transferência de Bens']/ancestor::a"
        ))
    )
    botao.click()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@title='Criar']"
    )))
    botao.click()
    time.sleep(1)
    driver.find_element(
        By.ID, "form_transferenciaBemM:codigoLocalOrigem:field"
    ).send_keys(origem)

    try:
        driver.find_element(
            By.ID, "form_transferenciaBemM:codigoLocalDestino:field"
        ).send_keys(destino)
    except:
        enviar_telegram("Destino invalido")
        time.sleep(3)
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH, "//a[contains(@id, 'botaoFecharJanela')]"
        )))
        botao.click()
        time.sleep(2)
        botao = wait.until(EC.element_to_be_clickable((
            By.ID, "formMenuModal:botaoMenuModal"
        )))
        botao.click()
        time.sleep(2)
        img = wait.until(EC.presence_of_element_located((
            By.XPATH,
            "//img[@title='Voltar']"
        )))
        
        ActionChains(driver).move_to_element(img).perform()
        time.sleep(1)
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH, "//a[.//span[text()='Voltar']]"
        )))
        botao.click()


        print("Transferência finalizada!")

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:cmdl_salvar"))
    )
    botao.click()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))

    botao.click()
    time.sleep(1)

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:aba_670280:header:inactive"))
    )
    botao.click()
    time.sleep(1)

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Inserir Bens']"
    )))
    botao.click()
    time.sleep(1)

    driver.find_element(
        By.ID,
        "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
    ).send_keys(objeto)
    driver.find_element(
        By.ID,
        "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
    ).send_keys(Keys.ENTER)

    time.sleep(1)

    botao = wait.until(
        EC.element_to_be_clickable((
            By.ID,
            "form_transferenciaBemM:dataTableModalInsereBens:0:divDataAquisicaoItemTransferenciaBem"
        ))
    )
    botao.click()

    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((By.XPATH, "//div[contains(@id, 'msgModalInserirBensItemTransferencia')]//input[@value='Inserir']")))
    botao.click()
    time.sleep(1)

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar todas as mensagens']"
    )))

    botao.click()
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Encerrar']"
    )))
    botao.click()
    time.sleep(1)

    wait.until(EC.alert_is_present())


    driver.switch_to.alert.accept()

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))
    botao.click()


    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Termo de Transferência de Bens Selecionados']"
    )))
    xpath_pdf = "//div[contains(@class, 'rf-ddm-itm') and contains(@class, 'linkRelatorio') and .//span[text()='PDF']]"
    try:
        impressora = wait.until(EC.presence_of_element_located((
            By.XPATH, "//*[contains(@id, '3z_1_2_1_2_3_label')]"
        )))
        ActionChains(driver).move_to_element(impressora).perform()
        print(" Mouse movido para a impressora")
        time.sleep(1)

        pdf_item = wait.until(EC.presence_of_element_located((By.XPATH, xpath_pdf)))
        
        print(f" PDF encontrado! ID: {pdf_item.get_attribute('id')}")
        

        driver.execute_script("arguments[0].click();", pdf_item)
        print(" Clique enviado!")

    except Exception as e:
        print(f" Erro: {e}")
    time.sleep(20)
    print("Tentando clicar")




    wait = WebDriverWait(driver, 30)


    wait.until(EC.presence_of_element_located(("tag name", "apryse-webviewer")))

    driver.execute_script("""
    const viewer = document.querySelector("apryse-webviewer");
    const shadow = viewer.shadowRoot;

    // Botão download pelo data-element
    const btn = shadow.querySelector('[data-element="downloadButton"]');

    if (btn) {
        btn.scrollIntoView({behavior: "smooth", block: "center"});
        btn.click();
        console.log("Download clicado");
    } else {
        console.log("Botão não encontrado");
    }
    """)






    time.sleep(3)
    renomear_e_mover_pdf(chamado)
    enviar_telegram("GRP da tranferência a " + destino +  " salvo na pasta correta.")
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "(//a[contains(@id, 'botaoFecharJanela')])[2]"
    )))
    driver.execute_script("arguments[0].click();", botao)

    time.sleep(3)
    time.sleep(3)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//a[contains(@id, 'botaoFecharJanela')]"
    )))
    botao.click()
    time.sleep(2)
    botao = wait.until(EC.element_to_be_clickable((
        By.ID, "formMenuModal:botaoMenuModal"
    )))
    botao.click()
    time.sleep(2)
    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Voltar']"
    )))
    
    ActionChains(driver).move_to_element(img).perform()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//a[.//span[text()='Voltar']]"
    )))
    botao.click()


    print("Transferência finalizada!")

    enviar_telegram( "✅ Transferência realizada com sucesso do "+ objeto +" de " + origem +" para o"+ destino + ", sob o chamado "+ chamado)



def consultaEmMassa(driver, wait):

    with open(ARQUIVO_ENTRADA, "r", encoding="utf-8") as f:
        objetos = [linha.strip() for linha in f if linha.strip()]



    saida = open(ARQUIVO_SAIDA, "w", encoding="utf-8")

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "formModalMenu:j_id_9b_8"))
    )
    botao.click()
    time.sleep(1)
    for objeto in objetos:
        driver.find_element(
                By.ID, "form_consultaBensMoveisM:codigoBem:fieldNumerico1:field"
            ).send_keys(objeto)
        driver.find_element(
                By.ID, "form_consultaBensMoveisM:codigoBem:fieldNumerico1:field"
            ).send_keys(Keys.ENTER)
        time.sleep(1)
        try:
            elemento = driver.find_element(By.XPATH,
                "//a[@rel='detalhes']"
            )
            texto = elemento.text
        except:
            
            botao = wait.until(EC.element_to_be_clickable((
                By.XPATH,
                "//img[@title='Fechar todas as mensagens']"
            )))
            texto = "elemento não encontrado"
            botao.click()

        
        linha = f"{objeto} | {texto}\n"
        saida.write(linha)
        saida.flush()  
        driver.find_element(
                By.ID, "form_consultaBensMoveisM:codigoBem:fieldNumerico1:field"
            ).clear()

        print("OK:", linha.strip())

    saida.close()

    print("\nProcesso finalizado. Arquivo salvo em resultado.txt")


def tranferenciaEmMassa(destino,chamado,driver,wait):
    with open("resultado_organizado.txt", "r", encoding="utf-8") as f:
        linhas = f.readlines()
        primeira = linhas[0]
        objeto, origem = primeira.split(" | ")[0], primeira.split(" | ")[1].split(" - ")[0]



    print("Iniciando transferência...")
    enviar_telegram("Iniciando transferência...")

    if(origem == "inexistente"):
        enviar_telegram("O Objeto não foi encontrado.")
        return

    botao = wait.until(
        EC.element_to_be_clickable((
            By.XPATH, 
            "//span[text()='Transferência de Bens']/ancestor::a"
        ))
    )
    botao.click()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@title='Criar']"
    )))
    botao.click()
    time.sleep(1)
    driver.find_element(
        By.ID, "form_transferenciaBemM:codigoLocalOrigem:field"
    ).send_keys(origem)

    try:
        driver.find_element(
            By.ID, "form_transferenciaBemM:codigoLocalDestino:field"
        ).send_keys(destino)
    except:
        enviar_telegram("Destino invalido")
        time.sleep(3)
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH, "//a[contains(@id, 'botaoFecharJanela')]"
        )))
        botao.click()
        time.sleep(2)
        botao = wait.until(EC.element_to_be_clickable((
            By.ID, "formMenuModal:botaoMenuModal"
        )))
        botao.click()
        time.sleep(2)
        img = wait.until(EC.presence_of_element_located((
            By.XPATH,
            "//img[@title='Voltar']"
        )))
        
        ActionChains(driver).move_to_element(img).perform()
        time.sleep(1)
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH, "//a[.//span[text()='Voltar']]"
        )))
        botao.click()


        print("Transferência finalizada!")

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:cmdl_salvar"))
    )
    botao.click()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))

    botao.click()
    time.sleep(1)

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:aba_670280:header:inactive"))
    )
    botao.click()
    time.sleep(1)
    qtd_patri = 0
    

    

    for linha in linhas:
        objeto, origem = linha.split(" | ")[0], linha.split(" | ")[1].split(" - ")[0]
        print("Inserindo "+ objeto)
        time.sleep(1)
        botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Inserir Bens']"
        )))
        botao.click()
        time.sleep(1)

        driver.find_element(
            By.ID,
            "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
        ).send_keys(objeto)
        driver.find_element(
            By.ID,
            "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
        ).send_keys(Keys.ENTER)

        time.sleep(1)
        try:
            botao = wait.until(
                EC.element_to_be_clickable((
                    By.ID,
                    "form_transferenciaBemM:dataTableModalInsereBens:0:divDataAquisicaoItemTransferenciaBem"
                ))
            )
            botao.click()

            time.sleep(0.5)
            botao = wait.until(EC.element_to_be_clickable((By.XPATH, "//div[contains(@id, 'msgModalInserirBensItemTransferencia')]//input[@value='Inserir']")))
            botao.click()
            time.sleep(1)
            qtd_patri += 1
        except:
            print(objeto +" Não passou")

            try:
                botao = wait.until(EC.element_to_be_clickable((
                    By.XPATH,
                    "//img[@title='Fechar todas as mensagens']"
                )))
                botao.click()
                with open("Patrimonios_ruins.txt", "a", encoding="utf-8") as f:
                    f.write(str(objeto) + "\n")
            except:
                print("Sem mensagens a fechar")
                with open("Patrimonios_ruins.txt", "a", encoding="utf-8") as f:
                    f.write(str(objeto) + "\n")

        try:
            botao = wait.until(EC.element_to_be_clickable((
                By.XPATH,
                "//img[@title='Fechar todas as mensagens']"
            )))

            botao.click()
        except:
            botao = wait.until(
                EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:j_id_a7_d_2_so_38_ep"))
            )
            botao.click()
            time.sleep(1)
    if qtd_patri == 0:
        print("Não teve patrimonios")
        time.sleep(1)
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH,
            "//input[@value='Excluir']"
        )))

        botao.click()
        time.sleep(1)
        wait.until(EC.alert_is_present())


        driver.switch_to.alert.accept()
        time.sleep(1)
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH,
            "//img[@title='Fechar Mensagem']"
        )))
        botao.click()
        time.sleep(1)
        botao = wait.until(
            EC.element_to_be_clickable((By.ID, "j_id_a7_4:botaoFecharJanela"))
        )
        botao.click()
        time.sleep(1)
        botao = wait.until(EC.element_to_be_clickable((
        By.ID, "formMenuModal:botaoMenuModal"
        )))
        botao.click()
        time.sleep(2)
        img = wait.until(EC.presence_of_element_located((
            By.XPATH,
            "//img[@title='Voltar']"
        )))
        
        ActionChains(driver).move_to_element(img).perform()
        time.sleep(1)
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH, "//a[.//span[text()='Voltar']]"
        )))
        botao.click()

        enviar_telegram("Sem objetos transferiveis na transferencia atual")

    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Encerrar']"
    )))
    botao.click()
    time.sleep(1)

    wait.until(EC.alert_is_present())


    driver.switch_to.alert.accept()

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))
    botao.click()


    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Termo de Transferência de Bens Selecionados']"
    )))
    xpath_pdf = "//div[contains(@class, 'rf-ddm-itm') and contains(@class, 'linkRelatorio') and .//span[text()='PDF']]"
    try:
        impressora = wait.until(EC.presence_of_element_located((
            By.XPATH, "//*[contains(@id, '3z_1_2_1_2_3_label')]"
        )))
        ActionChains(driver).move_to_element(impressora).perform()
        print("✅ Mouse movido para a impressora")
        time.sleep(1)
        

        pdf_item = wait.until(EC.presence_of_element_located((By.XPATH, xpath_pdf)))
        
        print(f"✅ PDF encontrado! ID: {pdf_item.get_attribute('id')}")
        

        driver.execute_script("arguments[0].click();", pdf_item)
        print("🚀 Clique enviado!")

    except Exception as e:
        print(f"❌ Erro: {e}")
    time.sleep(20)
    print("Tentando clicar")




    wait = WebDriverWait(driver, 30)


    wait.until(EC.presence_of_element_located(("tag name", "apryse-webviewer")))

    driver.execute_script("""
    const viewer = document.querySelector("apryse-webviewer");
    const shadow = viewer.shadowRoot;

    // Botão download pelo data-element
    const btn = shadow.querySelector('[data-element="downloadButton"]');

    if (btn) {
        btn.scrollIntoView({behavior: "smooth", block: "center"});
        btn.click();
        console.log("Download clicado");
    } else {
        console.log("Botão não encontrado");
    }
    """)






    time.sleep(3)
    renomear_e_mover_pdf(chamado)
    
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "(//a[contains(@id, 'botaoFecharJanela')])[2]"
    )))
    driver.execute_script("arguments[0].click();", botao)

    time.sleep(3)
    time.sleep(3)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//a[contains(@id, 'botaoFecharJanela')]"
    )))
    botao.click()
    time.sleep(2)
    botao = wait.until(EC.element_to_be_clickable((
        By.ID, "formMenuModal:botaoMenuModal"
    )))
    botao.click()
    time.sleep(2)
    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Voltar']"
    )))
    
    ActionChains(driver).move_to_element(img).perform()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//a[.//span[text()='Voltar']]"
    )))
    botao.click()


    print("Transferência finalizada!")






def consulta(objeto,driver,wait, chamado_dentro_de_função=False,):
    

    botao = wait.until(
        EC.element_to_be_clickable((
            By.XPATH, 
            "//span[text()='Consulta de Bens Móveis']/ancestor::a"
        ))
    )
    botao.click()
    time.sleep(1)
    driver.find_element(
            By.ID, "form_consultaBensMoveisM:codigoBem:fieldNumerico1:field"
        ).send_keys(objeto)
    driver.find_element(
            By.ID, "form_consultaBensMoveisM:codigoBem:fieldNumerico1:field"
        ).send_keys(Keys.ENTER)
    time.sleep(1)
    try:
        elemento = driver.find_element(By.XPATH, "//tr[contains(@id, 'dataTable:0')]//td[4]//a[@rel='detalhes']")
        texto = elemento.text
        print(texto)
    except:
        enviar_telegram("Esse objeto não existe, hein.")
        print("OBJ não encontrado.")
        botao = wait.until(EC.element_to_be_clickable((
            By.XPATH,
            "//img[@title='Fechar todas as mensagens']"
        )))

        botao.click()
        texto ="inexistente"
    

    

    time.sleep(3)
    botao = wait.until(EC.element_to_be_clickable((By.XPATH,
                "//a[contains(@id,'botaoFecharJanela')]"
            )))
    botao.click()
    time.sleep(2)
    botao = wait.until(EC.element_to_be_clickable((By.XPATH,
                "//a[contains(@id,'botaoMenuModal')]"
            )))
    botao.click()
    time.sleep(2)
    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Voltar']"
    )))
    
    ActionChains(driver).move_to_element(img).perform()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//a[.//span[text()='Voltar']]"
    )))
    botao.click()
    if texto!="inexistente":
        enviar_telegram("Ele esta no: " + texto)
    if(chamado_dentro_de_função):
        return texto.split(" ")[0]

    
# ================= FUNÇÃO PRINCIPAL =================

def transferir(objeto ,chamado,driver,wait):

    time.sleep(1)
    try:
        origem = consulta(objeto,driver,wait,True)

    
    except:
        enviar_telegram("Objeto nem existe...")
        return

    print("Iniciando transferência...")
    enviar_telegram("Iniciando transferência...")

    botao = wait.until(
        EC.element_to_be_clickable((
            By.XPATH, 
            "//span[text()='Transferência de Bens']/ancestor::a"
        ))
    )
    botao.click()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@title='Criar']"
    )))
    botao.click()
    time.sleep(1)
    driver.find_element(
        By.ID, "form_transferenciaBemM:codigoLocalOrigem:field"
    ).send_keys(origem)

    driver.find_element(
        By.ID, "form_transferenciaBemM:codigoLocalDestino:field"
    ).send_keys("4128")
    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:cmdl_salvar"))
    )
    botao.click()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))

    botao.click()
    time.sleep(1)

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:aba_670280:header:inactive"))
    )
    botao.click()
    time.sleep(1)

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Inserir Bens']"
    )))
    botao.click()
    time.sleep(1)

    driver.find_element(
        By.ID,
        "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
    ).send_keys(objeto)
    driver.find_element(
        By.ID,
        "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
    ).send_keys(Keys.ENTER)

    time.sleep(1)

    botao = wait.until(
        EC.element_to_be_clickable((
            By.ID,
            "form_transferenciaBemM:dataTableModalInsereBens:0:divDataAquisicaoItemTransferenciaBem"
        ))
    )
    botao.click()

    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((By.XPATH, "//div[contains(@id, 'msgModalInserirBensItemTransferencia')]//input[@value='Inserir']")))
    botao.click()
    time.sleep(1)

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar todas as mensagens']"
    )))

    botao.click()
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Encerrar']"
    )))
    botao.click()
    time.sleep(1)

    wait.until(EC.alert_is_present())


    driver.switch_to.alert.accept()

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))
    botao.click()


    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Termo de Transferência de Bens Selecionados']"
    )))
    xpath_pdf = "//div[contains(@class, 'rf-ddm-itm') and contains(@class, 'linkRelatorio') and .//span[text()='PDF']]"
    try:
        impressora = wait.until(EC.presence_of_element_located((
            By.XPATH, "//*[contains(@id, '3z_1_2_1_2_3_label')]"
        )))
        ActionChains(driver).move_to_element(impressora).perform()
        print(" Mouse movido para a impressora")
        time.sleep(1)
        

        pdf_item = wait.until(EC.presence_of_element_located((By.XPATH, xpath_pdf)))
        
        print(f"PDF encontrado! ID: {pdf_item.get_attribute('id')}")
        

        driver.execute_script("arguments[0].click();", pdf_item)
        print(" Clique enviado!")

    except Exception as e:
        print(f" Erro: {e}")
    time.sleep(20)
    print("Tentando clicar")




    wait = WebDriverWait(driver, 30)


    wait.until(EC.presence_of_element_located(("tag name", "apryse-webviewer")))

    driver.execute_script("""
    const viewer = document.querySelector("apryse-webviewer");
    const shadow = viewer.shadowRoot;

    // Botão download pelo data-element
    const btn = shadow.querySelector('[data-element="downloadButton"]');

    if (btn) {
        btn.scrollIntoView({behavior: "smooth", block: "center"});
        btn.click();
        console.log("Download clicado");
    } else {
        console.log("Botão não encontrado");
    }
    """)






    time.sleep(3)
    renomear_e_mover_pdf(chamado)
    enviar_telegram("GRP da tranferência do destino ao nosso CPD salvo na pasta correta.")
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "(//a[contains(@id, 'botaoFecharJanela')])[2]"
    )))
    driver.execute_script("arguments[0].click();", botao)

    time.sleep(3)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@title='Criar']"
    )))
    botao.click()
    time.sleep(1)
    driver.find_element(
        By.ID, "form_transferenciaBemM:codigoLocalOrigem:field"
    ).send_keys("4128")

    driver.find_element(
        By.ID, "form_transferenciaBemM:codigoLocalDestino:field"
    ).send_keys("4126")

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:cmdl_salvar"))
    )
    botao.click()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))

    botao.click()
    time.sleep(1)

    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "form_transferenciaBemM:aba_670280:header:inactive"))
    )
    botao.click()
    time.sleep(1)

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Inserir Bens']"
    )))
    botao.click()
    time.sleep(1)

    driver.find_element(
        By.ID,
        "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
    ).send_keys(objeto)
    driver.find_element(
        By.ID,
        "form_transferenciaBemM:campoCodigoBem:fieldNumerico1:field"
    ).send_keys(Keys.ENTER)

    time.sleep(1)

    botao = wait.until(
        EC.element_to_be_clickable((
            By.ID,
            "form_transferenciaBemM:dataTableModalInsereBens:0:divDataAquisicaoItemTransferenciaBem"
        ))
    )
    botao.click()

    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((By.XPATH, "//div[contains(@id, 'msgModalInserirBensItemTransferencia')]//input[@value='Inserir']")))
    botao.click()
    time.sleep(1)

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar todas as mensagens']"
    )))

    botao.click()
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//input[@value='Encerrar']"
    )))
    botao.click()
    time.sleep(1)

    wait.until(EC.alert_is_present())


    driver.switch_to.alert.accept()

    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH,
        "//img[@title='Fechar Mensagem']"
    )))
    botao.click()


    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Termo de Transferência de Bens Selecionados']"
    )))
    xpath_pdf = "//div[contains(@class, 'rf-ddm-itm') and contains(@class, 'linkRelatorio') and .//span[text()='PDF']]"
    try:
        impressora = wait.until(EC.presence_of_element_located((
            By.XPATH, "//*[contains(@id, '3z_1_2_1_2_3_label')]"
        )))
        ActionChains(driver).move_to_element(impressora).perform()
        print(" Mouse movido para a impressora")
        time.sleep(1) 
        

        pdf_item = wait.until(EC.presence_of_element_located((By.XPATH, xpath_pdf)))
        
        print(f" PDF encontrado! ID: {pdf_item.get_attribute('id')}")
        

        driver.execute_script("arguments[0].click();", pdf_item)
        print(" Clique enviado!")

    except Exception as e:
        print(f" Erro: {e}")
    time.sleep(20)
    print("Tentando clicar")




    wait = WebDriverWait(driver, 30)


    wait.until(EC.presence_of_element_located(("tag name", "apryse-webviewer")))

    driver.execute_script("""
    const viewer = document.querySelector("apryse-webviewer");
    const shadow = viewer.shadowRoot;

    // Botão download pelo data-element
    const btn = shadow.querySelector('[data-element="downloadButton"]');

    if (btn) {
        btn.scrollIntoView({behavior: "smooth", block: "center"});
        btn.click();
        console.log("Download clicado");
    } else {
        console.log("Botão não encontrado");
    }
    """)






    time.sleep(3)
    renomear_e_mover_pdf(chamado)
    enviar_telegram("GRP da tranferência do nosso CPD a capital salvo na pasta correta.")
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "(//a[contains(@id, 'botaoFecharJanela')])[2]"
    )))
    driver.execute_script("arguments[0].click();", botao)
    time.sleep(3)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//a[contains(@id, 'botaoFecharJanela')]"
    )))
    botao.click()
    time.sleep(2)
    botao = wait.until(EC.element_to_be_clickable((
        By.ID, "formMenuModal:botaoMenuModal"
    )))
    botao.click()
    time.sleep(2)
    img = wait.until(EC.presence_of_element_located((
        By.XPATH,
        "//img[@title='Voltar']"
    )))
    
    ActionChains(driver).move_to_element(img).perform()
    time.sleep(1)
    botao = wait.until(EC.element_to_be_clickable((
        By.XPATH, "//a[.//span[text()='Voltar']]"
    )))
    botao.click()


    print("Transferência finalizada!")

    enviar_telegram( " Transferência realizada com sucesso do "+ objeto +" de " + origem +" para a rota capital, sob o chamado "+ chamado)




# ================= LOGIN =================

def abrir(driver,wait):

    global ultimo_update

    driver.get("https://tjse.thema.inf.br/grp/home.faces")

    wait.until(EC.presence_of_element_located((By.ID, "loginForm:usuario")))

    driver.find_element(By.ID, "loginForm:usuario").send_keys("LOGIN")
    driver.find_element(By.ID, "loginForm:senha").send_keys("SENHA")


    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "loginForm:login"))
    )

    driver.execute_script("arguments[0].click();", botao)


    botao = wait.until(
        EC.element_to_be_clickable((By.ID, "formAdministracao:administracao_1"))
    )
    botao.click()


    print("Login OK")

    print("Procurando updates...")

def enfileira():
    global ultimo_update
    while True:
        try:
            resp = requests.get(
                f"{URL}/getUpdates",
                params={
                    "offset": ultimo_update + 1,
                    "timeout": 10
                },
                timeout=15
            ).json()

        except Exception as e:
            print("Erro Telegram:", e)
            time.sleep(5)
            continue  # ← volta pro início do while, não deixa chegar no resp["result"]

        if "result" not in resp or not resp["result"]:
            time.sleep(5)
            continue  # ← esse continue também é importante

        for update in resp["result"]:
            ultimo_update = update["update_id"]
            salvar_ultimo_update(ultimo_update)

            if "message" not in update:
                continue

            msg = update["message"]
            texto = msg.get("text", "").strip()

            print("📩 Recebido:", texto)
            fila_de_updates.put(texto)

def consumir():
    
    while True:
        texto = fila_de_updates.get()

        if texto.startswith("/t"):
            driver = webdriver.Chrome(options=options)
            wait = WebDriverWait(driver, 25)

            partes = texto.split(",")

            if len(partes) < 3 or len(partes) > 3:
                enviar_telegram("Formato inválido. Use: /t,OBJETO,ORIGEM,CHAMADO")



            objeto = partes[1].strip()
            chamado = partes[2].strip()


            try:
                abrir(driver,wait)
                transferir(objeto, chamado,driver,wait)
                driver.quit()
            except Exception as e:

                print("Erro na transferência:", e)

                enviar_telegram(f"Erro ao transferir: {e}")
            fila_de_updates.task_done()
        elif texto.startswith("/est"):
            driver = webdriver.Chrome(options=options)
            wait = WebDriverWait(driver, 25)
            partes = texto.split(",")

            if len(partes) < 4 or len(partes) > 4:
                enviar_telegram("Formato inválido. Use: /t,OBJETO,DESTINO,CHAMADO")



            objeto = partes[1].strip()
            destino = partes[2].strip()
            chamado = partes[3].strip()


            try:
                abrir(driver,wait)
                transferiresp(objeto, destino, chamado,driver,wait)
                driver.quit()
            except Exception as e:

                print("Erro na transferência:", e)

                enviar_telegram(f"Erro ao transferir: {e}")
            fila_de_updates.task_done()
        elif texto.startswith("/x"):
            driver = webdriver.Chrome(options=options)
            wait = WebDriverWait(driver, 25)
            partes = texto.split(",")

            if len(partes) < 3 or len(partes) > 3:
                enviar_telegram("Formato inválido. Use: /x,DESTINO,CHAMADO")




            destino = partes[1].strip()
            chamado = partes[2].strip()


            try:
                abrir(driver,wait)
                tranferenciaEmMassa(destino, chamado,driver,wait)
                driver.quit()
            except Exception as e:

                print("Erro na transferência:", e)

                enviar_telegram(f"Erro ao transferir: {e}")
            fila_de_updates.task_done()

        elif texto.startswith("/c"):
            driver = webdriver.Chrome(options=options)
            wait = WebDriverWait(driver, 25)
            partes = texto.split(",")

            if len(partes) < 2 or len(partes) > 2:
                enviar_telegram("Formato inválido. Use: /c,OBJETO")



            objeto = partes[1].strip()
            


            try:
                abrir(driver,wait)
                consulta(objeto,driver,wait)
                driver.quit()
            except Exception as e:

                print("Erro na transferência:", e)

                enviar_telegram(f"Erro ao transferir: {e}")
            fila_de_updates.task_done()
        elif texto.startswith("/massa"):
            driver = webdriver.Chrome(options=options)
            wait = WebDriverWait(driver, 25)
            try:
                abrir(driver,wait)
                consultaEmMassa(driver,wait)
            except Exception as e:

                print("Erro na transferência:", e)

                enviar_telegram(f"Erro ao transferir: {e}")
            fila_de_updates.task_done()
        else:
            enviar_telegram("Esse comando tá incorreto")
            fila_de_updates.task_done()
            





# ================= START =================

threadEnfileira = threading.Thread(target=enfileira).start()
threadConsumidora1 = threading.Thread(target=consumir).start()
threadConsumidora2 = threading.Thread(target=consumir).start()
threadConsumidora3 = threading.Thread(target=consumir).start()
print("Threads Criadas...Aguardando comando.")

