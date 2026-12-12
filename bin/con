#!/usr/bin/env python3
# PYTHON_ARGCOMPLETE_OK
import argparse
import os
import shutil
import subprocess
import sys
import argcomplete

LOCAL_IMAGES = {
    "ubuntu": "my-ubuntu",
    "arch": "my-arch",
    "fedora": "my-fedora",
}


def allow_xhost(dry_run: bool = False) -> None:
    if shutil.which("xhost") is None:
        return
    if dry_run:
        print("xhost +local:")
        return
    subprocess.run(
        ["xhost", "+local:"],
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL,
        check=False,
    )


def build_podman_run_cmd(args: argparse.Namespace) -> list[str]:
    home = os.path.expanduser("~")
    uid = os.getuid()
    runtime_dir = os.environ.get("XDG_RUNTIME_DIR", f"/run/user/{uid}")
    display = os.environ.get("DISPLAY", ":0")
    wayland_display = os.environ.get("WAYLAND_DISPLAY", "wayland-0")

    cmd = [
        "podman",
        "run",
        "-it",
        "--name",
        args.name,
        "--gpus=all",
        "--stop-timeout=1",
        "--shm-size=16g",
        "--userns=keep-id",
        "--security-opt",
        "label=disable",
        "-v",
        f"{home}:{home}",
        "-w",
        home,
        "-e",
        f"DISPLAY={display}",
        "-e",
        f"WAYLAND_DISPLAY={wayland_display}",
        "-v",
        "/tmp/.X11-unix:/tmp/.X11-unix",
        "-e",
        f"XDG_RUNTIME_DIR={runtime_dir}",
        "--tmpfs",
        f"{runtime_dir}:U,mode=700",
        "-v",
        f"{runtime_dir}/{wayland_display}:{runtime_dir}/{wayland_display}",
        "-v",
        f"{runtime_dir}/pipewire-0:{runtime_dir}/pipewire-0",
        "-v",
        f"{runtime_dir}/pulse:{runtime_dir}/pulse",
        "-e",
        "LANG=ko_KR.UTF-8",
        "-e",
        "LC_ALL=ko_KR.UTF-8",
        "-e",
        "GTK_IM_MODULE=fcitx",
        "-e",
        "QT_IM_MODULE=fcitx",
        "-e",
        "XMODIFIERS=@im=fcitx",
        "-v",
        "/home/dani/.cache-ubuntu:/home/dani/.cache:Z",
    ]

    for disk in args.disk:
        abs_disk = os.path.abspath(disk)
        cmd.extend(["-v", f"{abs_disk}:{abs_disk}"])

    bus_sock = os.path.join(runtime_dir, "bus")
    if os.path.exists(bus_sock):
        cmd.extend([
            "-v",
            f"{bus_sock}:{bus_sock}",
            "-e",
            f"DBUS_SESSION_BUS_ADDRESS=unix:path={bus_sock}",
        ])

    cmd.append(args.image)
    if args.command:
        cmd.extend(args.command)

    return cmd


def exec_cmd(cmd: list[str], dry_run: bool = False) -> int:
    if dry_run:
        print(" ".join(cmd))
        return 0
    return subprocess.run(cmd).returncode


def resolve_image(distro: str) -> str:
    key = distro.lower()
    if key in LOCAL_IMAGES:
        return LOCAL_IMAGES[key]
    raise ValueError(f"지원하지 않는 배포판이야: {distro} (사용 가능: ubuntu, arch, fedora)")


def main() -> int:
    if shutil.which("podman") is None:
        print("podman 명령을 찾을 수 없어.", file=sys.stderr)
        return 1

    parser = argparse.ArgumentParser(prog="con")
    subparsers = parser.add_subparsers(dest="subcommand", required=True)

    run_parser = subparsers.add_parser("run", help="podman run으로 컨테이너 실행")
    run_parser.add_argument(
        "distro",
        nargs="?",
        choices=["ubuntu", "arch", "fedora"],
        default="fedora",
        help="실행할 배포판 (ubuntu, arch, fedora / 기본값: fedora)",
    )
    run_parser.add_argument(
        "name",
        nargs="?",
        default=None,
        help="컨테이너 이름 (생략 시 배포판 이름으로 자동 지정)",
    )
    run_parser.add_argument("--image", default=None, help="커스텀 이미지 직접 지정")
    run_parser.add_argument("-d", "--disk", action="append", default=[])
    run_parser.add_argument("--dry-run", action="store_true")
    run_parser.add_argument("command", nargs=argparse.REMAINDER)

    list_parser = subparsers.add_parser("list", help="컨테이너 목록 조회")
    list_parser.add_argument("--dry-run", action="store_true")

    cr_parser = subparsers.add_parser("cr", help="컨테이너 생성")
    cr_parser.add_argument(
        "distro",
        choices=["ubuntu", "arch", "fedora"],
        help="선택할 배포판 (ubuntu, arch, fedora)",
    )
    cr_parser.add_argument("-n", "--name", required=True, help="생성할 컨테이너 이름")
    cr_parser.add_argument("--image", default=None, help="커스텀 이미지 직접 지정")
    cr_parser.add_argument("-d", "--disk", action="append", default=[])
    cr_parser.add_argument("--dry-run", action="store_true")

    dc_parser = subparsers.add_parser("dc", help="컨테이너 삭제")
    dc_parser.add_argument("name", help="삭제할 컨테이너 이름")
    dc_parser.add_argument("--dry-run", action="store_true")

    di_parser = subparsers.add_parser("di", help="이미지 삭제")
    di_parser.add_argument("name", help="삭제할 이미지 이름")
    di_parser.add_argument("--dry-run", action="store_true")

    start_parser = subparsers.add_parser("st", help="기존 컨테이너 시작 및 접속")
    start_parser.add_argument("name", nargs="?", default="fedora")
    start_parser.add_argument("--dry-run", action="store_true")

    argcomplete.autocomplete(parser)
    args = parser.parse_args()

    if args.subcommand == "di":
        return exec_cmd(["podman", "rmi", args.name], dry_run=args.dry_run)

    if args.subcommand == "st":
        allow_xhost(dry_run=args.dry_run)
        return exec_cmd(["podman", "start", "-ai", args.name], dry_run=args.dry_run)

    if args.subcommand == "run":
        allow_xhost(dry_run=args.dry_run)
        if args.image is None:
            args.image = resolve_image(args.distro)
        if args.name is None:
            args.name = args.distro
        cmd_args = args.command[1:] if args.command and args.command[0] == "--" else args.command
        args.command = cmd_args
        return exec_cmd(build_podman_run_cmd(args), dry_run=args.dry_run)

    if args.subcommand == "list":
        return exec_cmd(["podman", "ps", "-a"], dry_run=args.dry_run)

    if args.subcommand == "cr":
        allow_xhost(dry_run=args.dry_run)
        if args.image is None:
            args.image = resolve_image(args.distro)
        args.command = []

        create_cmd = build_podman_run_cmd(args)
        create_cmd[1] = "create"
        return exec_cmd(create_cmd, dry_run=args.dry_run)

    if args.subcommand == "dc":
        return exec_cmd(["podman", "rm", "-f", args.name], dry_run=args.dry_run)

    return 1


if __name__ == "__main__":
    sys.exit(main())
