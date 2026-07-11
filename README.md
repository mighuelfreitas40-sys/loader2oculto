-- LOADER PÚBLICO (Esse é o script que você distribui)

local LINK_RAILWAY = "meu-loader-oculto-production.up.railway.app"
local ID_SECRETO = "loader_original_premium_999"

local sucesso, codigoRetornado = pcall(function()
    return game:HttpGet(LINK_RAILWAY .. ID_SECRETO)
end)

if sucesso and codigoRetornado then
    local executar = loadstring(codigoRetornado)
    if executar then
        executar() -- Injeta o loadstring do seu NovoAprendiz direto na memória
    else
        warn("[Erro] Falha ao compilar os dados do servidor.")
    end
else
    warn("[Erro] Servidor fora do ar ou sem conexao.")
end
