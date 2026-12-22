This placeholder file is the NRO's RomFS. The game ships its resources loose on the SD
card (sdmc:/switch/horizon/resources) and only mounts its own RomFS to satisfy the
homebrew runtime; an NRO without one makes Ryujinx throw instead of returning an error
from OpenDataStorageByCurrentProcess.
