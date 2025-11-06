.. file-id: 24078
.. generated: 2025-11-06T03:45:05.316167Z

Directive Stress Suite
======================

.. note::

    Fusce nec tellus sed augue semper porta.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_83.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 240px
.. code-block:: bash

    echo hello
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 50%
.. figure:: /images/fig_87.png
    :align: right
    :width: 480px

    Test only.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%
.. code-block:: toml

    a = 1
b = 2
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_20.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_65.png
    :align: center
    :width: 120px

    Sample caption.
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 240px
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. figure:: /images/fig_11.png
    :align: right
    :width: 480px

    Test only.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. figure:: /images/fig_59.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. code-block:: python

    print('hello')
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }
