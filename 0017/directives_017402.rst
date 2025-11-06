.. file-id: 17402
.. generated: 2025-11-06T03:45:04.142703Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_52.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_1.png
    :alt: example
    :align: right
    :width: 50%
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 75%
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 50%
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. figure:: /images/fig_30.png
    :align: left
    :width: 50%

    Test only.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_47.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 50%
.. code-block:: yaml

    key: value
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 120px

.. separator: 7

.. figure:: /images/fig_62.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.

.. separator: 6

.. code-block:: yaml

    key: value

.. separator: 5

.. code-block:: bash

    echo hello

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: yaml

    key: value
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: toml
