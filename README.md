"""Jogo de pronuncia em ingles para falantes de portugues."""

import asyncio
import os
import random
import re
import tempfile
import unicodedata

import sounddevice as sd
import speech_recognition as sr
from googletrans import Translator
from scipy.io import wavfile


SAMPLE_RATE = 16_000
MAX_ERRORS = 3

WORDS_BY_LEVEL = {
    "fácil": ["gato", "cachorro", "maçã", "leite", "sol"],
    "médio": ["casa", "escola", "amigo", "janela", "amarelo"],
    "difícil": [
        "tecnologia", "universidade", "informação", "pronúncia", "imaginação",
    ],
}
RECORD_SECONDS = {"fácil": 6, "médio": 5, "difícil": 4}


def normalize(text):
    """Normaliza maiusculas, acentos e pontuacao para comparar as respostas."""
    text = unicodedata.normalize("NFKD", text.casefold())
    text = "".join(char for char in text if not unicodedata.combining(char))
    return " ".join(re.sub(r"[^a-z0-9 ]", "", text).split())


def record_and_transcribe(seconds, recognizer):
    print(f"\n🎙️ Gravando por {seconds} segundos... fale em inglês!")
    audio = sd.rec(
        int(seconds * SAMPLE_RATE),
        samplerate=SAMPLE_RATE,
        channels=1,
        dtype="int16",
    )
    sd.wait()

    temp_path = None
    try:
        with tempfile.NamedTemporaryFile(suffix=".wav", delete=False) as audio_file:
            temp_path = audio_file.name
        wavfile.write(temp_path, SAMPLE_RATE, audio)
        with sr.AudioFile(temp_path) as source:
            recording = recognizer.record(source)
        return recognizer.recognize_google(recording, language="en-US")
    finally:
        if temp_path and os.path.exists(temp_path):
            os.remove(temp_path)


def confirmed_transcription(seconds, recognizer):
    while True:
        try:
            heard = record_and_transcribe(seconds, recognizer)
        except sr.UnknownValueError:
            print("😕 Não consegui entender.")
            if input("Enter = tentar novamente | q = sair: ").strip().lower() == "q":
                return None
            continue
        except sr.RequestError as error:
            raise RuntimeError(
                f"Não foi possível acessar o reconhecimento de voz: {error}"
            ) from error
        except (sd.PortAudioError, OSError) as error:
            raise RuntimeError(
                f"Não foi possível gravar o áudio. Verifique o microfone: {error}"
            ) from error

        print(f"👂 Entendi: “{heard}”")
        choice = input("Enter = confirmar | r = gravar de novo | q = sair: ")
        if choice.strip().lower() == "q":
            return None
        if choice.strip().lower() != "r":
            return heard


def choose_level():
    print("\nEscolha seu nível:")
    for number, level in enumerate(WORDS_BY_LEVEL, start=1):
        print(f"  {number} - {level.title()} (gravação de {RECORD_SECONDS[level]}s)")
    while True:
        choice = input("Nível [1-3]: ").strip()
        if choice in {"1", "2", "3"}:
            return list(WORDS_BY_LEVEL)[int(choice) - 1]
        print("Opção inválida. Digite 1, 2 ou 3.")


async def play_game(translator, recognizer):
    level = choose_level()
    score = 0
    errors = 0
    streak = 0
    boss_unlocked = False
    round_number = 0

    print(f"\n🚀 Nível {level.title()}! O jogo termina após {MAX_ERRORS} erros.")
    print("Dica: fale a tradução em inglês. Continue jogando para bater seu recorde!")

    while errors < MAX_ERRORS:
        round_number += 1
        portuguese = random.choice(WORDS_BY_LEVEL[level])
        print(f"\n{'=' * 34}\n📍 Rodada {round_number}")
        print(f"🇧🇷 Palavra: {portuguese}")
        heard = confirmed_transcription(RECORD_SECONDS[level], recognizer)
        if heard is None:
            print("\n👋 Você encerrou a partida.")
            break

        try:
            expected = (
                await translator.translate(portuguese, src="pt", dest="en")
            ).text
        except Exception as error:
            raise RuntimeError(
                f"Não foi possível traduzir “{portuguese}”: {error}"
            ) from error

        if normalize(heard) == normalize(expected):
            streak += 1
            earned = 10 + min(streak - 1, 5) * 2
            score += earned
            print(f"✅ Correto! +{earned} pontos. ⭐ Total: {score}")
            print(f"🔥 Sequência: {streak} | ❌ Erros: {errors}/{MAX_ERRORS}")
            if streak == 3 and not boss_unlocked:
                boss_unlocked = True
                print("🐉 DESAFIO BÔNUS DESBLOQUEADO! Vale 20 pontos.")
                bonus_word = random.choice(WORDS_BY_LEVEL[level])
                print(f"🇧🇷 Palavra bônus: {bonus_word}")
                bonus_heard = confirmed_transcription(RECORD_SECONDS[level], recognizer)
                if bonus_heard is None:
                    print("\n👋 Você encerrou a partida.")
                    break
                try:
                    bonus_expected = (
                        await translator.translate(bonus_word, src="pt", dest="en")
                    ).text
                except Exception as error:
                    raise RuntimeError(
                        f"Não foi possível traduzir “{bonus_word}”: {error}"
                    ) from error
                if normalize(bonus_heard) == normalize(bonus_expected):
                    score += 20
                    print(f"🏆 Desafio vencido! +20 pontos. Total: {score}")
                else:
                    errors += 1
                    streak = 0
                    print(f"❌ Quase! A resposta era “{bonus_expected}”.")
                    print(f"❌ Erros: {errors}/{MAX_ERRORS} | ⭐ Pontuação: {score}")
        else:
            streak = 0
            errors += 1
            print(f"❌ Não foi dessa vez. A tradução é “{expected}”.")
            print(f"❌ Erros: {errors}/{MAX_ERRORS} | ⭐ Pontuação: {score}")

    print("\n" + "=" * 34)
    print(
        f"🎮 Fim de jogo! Pontuação: {score} | "
        f"Erros: {errors}/{MAX_ERRORS} | Rodadas: {round_number}"
    )
    if errors == 0 and score >= 50:
        print("🌟 Lendário! Você dominou o microfone.")
    elif errors == MAX_ERRORS:
        print("🛑 Três erros! Fim da partida. Respire e tente bater seu recorde!")
    elif score > 0:
        print("👏 Muito bem! Continue praticando para subir sua pontuação.")
    else:
        print("💪 Cada tentativa é progresso. Volte quando quiser!")


async def main():
    print("=" * 38)
    print("       🎤 FALE CERTO 🎤")
    print(" Pratique inglês, uma palavra por vez!")
    print("=" * 38)
    translator = Translator()
    recognizer = sr.Recognizer()

    try:
        while True:
            try:
                await play_game(translator, recognizer)
            except RuntimeError as error:
                print(f"\n⚠️ {error}")
                print("Confira sua conexão com a internet e as permissões do microfone.")
                return

            if input("\nJogar novamente? [s/N]: ").strip().lower() != "s":
                print("👋 Obrigado por jogar! See you next time!")
                return
    finally:
        await translator.client.aclose()


if __name__ == "__main__":
    asyncio.run(main())
