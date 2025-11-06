.. file-id: 22830
.. generated: 2025-11-06T03:45:05.097771Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 50%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 120px

.. separator: 1

.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_68.png
    :align: left
    :width: 240px

    Performance case.
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 480px
.. figure:: /images/fig_56.png
    :align: center
    :width: 480px

    Sample caption.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_10.png
    :align: right
    :width: 50%

    Demo figure.
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. figure:: /images/fig_18.png
    :align: center
    :width: 75%

    Sample caption.
.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_28.png
    :align: right
    :width: 480px

    Sample caption.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_20.png
    :align: right
    :width: 120px

    Sample caption.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 1

.. figure:: /images/fig_83.png
    :align: right
    :width: 120px

    Sample caption.
.. code-block:: yaml

    key: value
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_10.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

    echo hello
.. code-block:: yaml

    key: value

.. separator: 10
